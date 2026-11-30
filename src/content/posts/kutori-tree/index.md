---
title: 珂朵莉树
published: 2026-11-30
description: CF896C 中关于珂朵莉树（ODT）的 split、assign 和四种区间操作。
image: ./kutori.png
tags: [技术, 数据结构]
category: 技术
draft: false
---

这是第一篇博客，对我来说有极其重要的意义。而选择珂朵莉树也是因为珂朵莉对我有极其重要的意义。
网络上已经有很多关于珂朵莉树的讲解，这篇文章只是因为我一定要在第一篇写珂朵莉。

珂朵莉树又叫 ODT（Old Driver Tree，老司机树），是一种建立在 `std::set` 上的“暴力”数据结构。它专门处理带**区间推平（assign）**的区间操作题：既然很多位置的值会被整体改成同一个数，那就没必要为每个位置单独维护。

# 模板题 CF896C Willem, Chtholly and Seniorious

题目链接：[CF896C](https://codeforces.com/problemset/problem/896/C)

题目大意：

> 给定 $n$ 个数字，第 $i$ 个数字为 $a_i$。有四种操作：
>
> - $1\ l\ r\ x$：把区间 $[l, r]$ 内的数都加上 $x$
> - $2\ l\ r\ x$：把区间 $[l, r]$ 内的数都赋值为 $x$
> - $3\ l\ r\ x$：输出区间 $[l, r]$ 中第 $x$ 小的元素的值
> - $4\ l\ r\ x\ y$：输出区间 $[l, r]$ 中所有元素的 $x$ 次幂之和模 $y$

其中 $1 \le n, m \le 10^5$，$1 \le seed, vmax \le 10^9$。

这题有个特点：**输入只给 $n, m, seed, vmax$，所有操作都是根据 `seed` 随机生成的**，强制在线。

# 核心思想

珂朵莉树的思路是：把相邻且值相同的数合并成一段，于是整个序列变成一个 $(l, r, x)$ 的三元组列表。这个三元组表示：从 $l$ 到 $r$ 的区间里，每个元素的值都是 $x$。这些三元组按 $l$ 放进 `std::set` 里，用 `l` 排序。

但如果输入的区间端点和已有的三元组对不上，比如一个三元组是 $(3, 5, 1)$，而输入的 $l$ 是 $4$，那么这时候就要把这个三元组切开，变成 $(3, 3, 1)$ 和 $(4, 5, 1)$；右端点同理，在 $r + 1$ 处切一刀。

切完之后，就能得到刚好被 $[l, r]$ 完整覆盖的三元组列表了。具体来说，`split(pos)` 负责把包含 $pos$ 的节点从 $pos$ 切开，返回左端点为 $pos$ 的那个节点。这样先 `split(r + 1)`、再 `split(l)`，迭代器区间 `[split(l), split(r + 1))` 里的节点就正好拼成 $[l, r]$。

然后四种操作分别是：

- 操作 1：遍历区间内的三元组，给每个值加上 $x$
- 操作 2：直接把这些三元组删掉，换成一个新的 $(l, r, x)$
- 操作 3：把三元组的值拿出来排序，同时记下每个值覆盖了多长，按长度累加就能找到第 $x$ 小
- 操作 4：和操作 1 一样遍历，每一段贡献“长度 × 值的 $x$ 次幂”，用快速幂加速
:::note 
 珂朵莉树的复杂度不像线段树那样有一个漂亮的上界，它和**当前区间数**强相关。
:::
- 单次 `split` 是 `lower_bound` 加一次插入，$O(\log n)$。
- 每次操作都要遍历区间内的节点，代价正比于节点数。
- 只有操作 2（assign）会减少节点数。每次 assign 最多新增 1 个节点，所以从头到尾节点总数是 $O(n + m)$ 级别的，assign 删掉的节点可以均摊掉。
- 但操作 1、3、4 只遍历、不合并。如果区间数一直很大，它们每次都要扫很多节点。

所以在**随机数据**下（或者 assign 足够多、值域不大导致节点很快被合并的情况下），节点数期望很小，整体期望复杂度大约是 $O((n + m) \log n)$；而最坏情况是 $O(nm)$——比如所有 $a_i$ 互不相同、又没有 assign，每次操作都要扫 $n$ 个节点。

# 具体实现

## 定义节点

```cpp
struct node {
    int l, r;
    mutable long long v;
    bool operator<(const node &o) const { return l < o.l; }
};

set<node> odt;
using IT = set<node>::iterator;
```

`v` 前面的 `mutable` 是必须的。`std::set` 里的元素对迭代器来说都是 const 的，不能直接写 `it->v += x`；把 `v` 声明成 `mutable`，就能在迭代器上直接修改它，而不用反复 erase/insert。比较函数只按 `l` 排序，因为任意两个节点的左端点不会相同。

## split：切分区间

```cpp
// 返回左端点为 pos 的节点迭代器；若 pos 落在某节点内部，则把该节点切开
IT split(int pos) {
    if (pos > n) return odt.end();          // 处理 r + 1 == n + 1 的情况
    IT it = odt.lower_bound(node{pos, 0, 0});
    if (it != odt.end() && it->l == pos) return it;
    --it;
    int l = it->l, r = it->r;
    long long v = it->v;
    odt.erase(it);
    odt.insert(node{l, pos - 1, v});
    return odt.insert(node{pos, r, v}).first;
}
```

`lower_bound` 找到第一个左端点不小于 `pos` 的节点；如果它正好以 `pos` 开头，那就不用切，直接返回。否则 `pos` 一定落在前一个节点内部，把它删掉，换成左右两半，返回右半的迭代器。

`if (pos > n) return odt.end();` 查询 $[l, r]$ 时要 `split(r + 1)`，当 $r = n$ 时就是 `split(n + 1)`；不特判的话会把最后一个节点切出一个 $(n+1, n)$ 的空区间

## assign：区间推平

```cpp
void assign(int l, int r, long long v) {
    IT itr = split(r + 1), itl = split(l);
    odt.erase(itl, itr);
    odt.insert(node{l, r, v});
}
```

**必须先把 `split(r + 1)` 算出来，再算 `split(l)`。** 如果反过来先 `split(l)` 拿到 `itl`，而 $l$ 和 $r + 1$ 恰好落在同一个节点里，那么接下来的 `split(r + 1)` 会把这个节点删掉重建，`itl` 就失效了。

assign 是整个数据结构唯一会让节点数变少的操作

## add：区间加

```cpp
void add(int l, int r, long long v) {
    IT itr = split(r + 1), itl = split(l);
    for (IT it = itl; it != itr; ++it) it->v += v;
}
```

切出区间后直接遍历，每个节点整体加 $v$。由于区间内每个位置加的是同一个数，同一段内的值仍然相等，所以不需要合并。

## kth：区间第 k 小

```cpp
long long kth(int l, int r, int k) {
    vector<pair<long long, int>> a;
    IT itr = split(r + 1), itl = split(l);
    for (IT it = itl; it != itr; ++it)
        a.push_back({it->v, it->r - it->l + 1});
    sort(a.begin(), a.end());
    for (auto &[v, len] : a) {
        if (k <= len) return v;
        k -= len;
    }
    return -1;
}
```

把每个节点的“值”和“覆盖长度”排序，然后按长度往后减。$k$ 是 1-indexed 的，所以是 `k <= len`

## sum：区间幂和

```cpp
long long qpow(long long a, long long b, long long p) {
    long long res = 1 % p;
    a %= p;
    while (b) {
        if (b & 1) res = res * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return res;
}

long long sum(int l, int r, long long x, long long y) {
    IT itr = split(r + 1), itl = split(l);
    long long ans = 0;
    for (IT it = itl; it != itr; ++it) {
        long long len = it->r - it->l + 1;
        ans = (ans + len % y * qpow(it->v, x, y)) % y;
    }
    return ans;
}
```
啊，就是快速幂

## 主函数与随机数

```cpp
long long rnd() {
    long long ret = seed;
    seed = (seed * 7 + 13) % 1000000007;
    return ret;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m >> seed >> vmax;
    for (int i = 1; i <= n; ++i)
        odt.insert(node{i, i, rnd() % vmax + 1});

    for (int i = 1; i <= m; ++i) {
        int op = rnd() % 4 + 1;
        int l = rnd() % n + 1, r = rnd() % n + 1;
        if (l > r) swap(l, r);

        long long x, y = 0;
        if (op == 3) x = rnd() % (r - l + 1) + 1;
        else x = rnd() % vmax + 1;
        if (op == 4) y = rnd() % vmax + 1;

        if (op == 1) add(l, r, x);
        else if (op == 2) assign(l, r, x);
        else if (op == 3) cout << kth(l, r, (int)x) << '\n';
        else cout << sum(l, r, x, y) << '\n';
    }
    return 0;
}
```

# 完整代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct node {
    int l, r;
    mutable long long v;
    bool operator<(const node &o) const { return l < o.l; }
};

int n, m;
long long seed, vmax;
set<node> odt;
using IT = set<node>::iterator;

long long rnd() {
    long long ret = seed;
    seed = (seed * 7 + 13) % 1000000007;
    return ret;
}

IT split(int pos) {
    if (pos > n) return odt.end();
    IT it = odt.lower_bound(node{pos, 0, 0});
    if (it != odt.end() && it->l == pos) return it;
    --it;
    int l = it->l, r = it->r;
    long long v = it->v;
    odt.erase(it);
    odt.insert(node{l, pos - 1, v});
    return odt.insert(node{pos, r, v}).first;
}

void assign(int l, int r, long long v) {
    IT itr = split(r + 1), itl = split(l);
    odt.erase(itl, itr);
    odt.insert(node{l, r, v});
}

void add(int l, int r, long long v) {
    IT itr = split(r + 1), itl = split(l);
    for (IT it = itl; it != itr; ++it) it->v += v;
}

long long kth(int l, int r, int k) {
    vector<pair<long long, int>> a;
    IT itr = split(r + 1), itl = split(l);
    for (IT it = itl; it != itr; ++it)
        a.push_back({it->v, it->r - it->l + 1});
    sort(a.begin(), a.end());
    for (auto &[v, len] : a) {
        if (k <= len) return v;
        k -= len;
    }
    return -1;
}

long long qpow(long long a, long long b, long long p) {
    long long res = 1 % p;
    a %= p;
    while (b) {
        if (b & 1) res = res * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return res;
}

long long sum(int l, int r, long long x, long long y) {
    IT itr = split(r + 1), itl = split(l);
    long long ans = 0;
    for (IT it = itl; it != itr; ++it) {
        long long len = it->r - it->l + 1;
        ans = (ans + len % y * qpow(it->v, x, y)) % y;
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m >> seed >> vmax;
    for (int i = 1; i <= n; ++i)
        odt.insert(node{i, i, rnd() % vmax + 1});

    for (int i = 1; i <= m; ++i) {
        int op = rnd() % 4 + 1;
        int l = rnd() % n + 1, r = rnd() % n + 1;
        if (l > r) swap(l, r);

        long long x, y = 0;
        if (op == 3) x = rnd() % (r - l + 1) + 1;
        else x = rnd() % vmax + 1;
        if (op == 4) y = rnd() % vmax + 1;

        if (op == 1) add(l, r, x);
        else if (op == 2) assign(l, r, x);
        else if (op == 3) cout << kth(l, r, (int)x) << '\n';
        else cout << sum(l, r, x, y) << '\n';
    }
    return 0;
}
```

# 最后

珂朵莉是世界上最幸福的女孩

