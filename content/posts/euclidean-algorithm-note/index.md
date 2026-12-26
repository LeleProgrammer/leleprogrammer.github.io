---
title: 【学习笔记】类欧几里得算法
date: 2026-12-26 11:19:19
updated: 2026-12-26 11:19:19
tags: [OI, 数学, 类欧几里得算法]
categories: [OI, 学习笔记]
---

# 类欧几里得算法学习笔记

> 本文完成编写后，使用 GPT-6.3 Astra 进行勘误和润色。

给定非负整数 $n,m,a,b$，其中 $m>0$，要求在 $\log$ 级别的时间复杂度求解

$$
\begin{aligned}
F(n,m,a,b) &= \sum\limits_{i=0}^{n-1} \lfloor \frac{ai+b}{m} \rfloor \\
G(n,m,a,b) &= \sum\limits_{i=0}^{n-1} \lfloor \frac{ai+b}{m} \rfloor ^2 \\
H(n,m,a,b) &= \sum\limits_{i=0}^{n-1} i \lfloor \frac{ai+b}{m} \rfloor
\end{aligned}
$$

## 求解 $F(n,m,a,b)$

将 $\lfloor \frac{ai+b}{m} \rfloor$ 的整数部分提出来，则

$$
F(n,m,a,b) = \sum\limits_{i=0}^{n-1} \lfloor \frac{(a \bmod m)i + (b \bmod m)}{m} \rfloor + \sum\limits_{i=0}^{n-1} i \lfloor \frac{a}{m} \rfloor + \sum\limits_{i=0}^{n-1} \lfloor \frac{b}{m} \rfloor
$$

化简可得

$$
F(n,m,a,b) = F(n,m,a \bmod m,b \bmod m) + \frac{n(n-1)}{2} \lfloor \frac{a}{m} \rfloor + n \lfloor \frac{b}{m} \rfloor
$$

下文在提取整数部分后，仍用 $a,b$ 表示 $a \bmod m,b \bmod m$，此时 $0 \le a,b < m$。

若 $n=0$ 或 $an+b<m$，则剩余部分的 $F,G,H$ 均为 $0$，直接返回。否则有 $a>0$。

将 $F(n,m,a,b)$ 看作是平面直角坐标系 $(i,j)$ 内直线 $j=\frac{ai+b}{m}$ 下方（含直线）、$i$ 轴上方（不含 $i$ 轴）且 $0 \le i < n$ 的整点数量，因此，$j$ 满足

$$
1 \le j \le \frac{ai+b}{m}
$$

简单推导一下，可得

$$
i \ge \frac{mj-b}{a}
$$

记

$$
\begin{aligned}
y&=an+b \\
q&=\lfloor \frac{y}{m} \rfloor \\
r&=y \bmod m
\end{aligned}
$$

枚举 $1 \le j \le q$。由于 $i$ 的右界是 $n-1$，那么满足条件的 $i$ 的个数为

$$
cnt_j = n - \lceil \frac{mj-b}{a} \rceil
$$

简单推导一下，可得

$$
cnt_j = \lfloor \frac{an+b-mj}{a} \rfloor
$$

这里可能会多枚举一行，但此时 $cnt_q=0$，不影响答案。

由于 $y=qm+r$，所以

$$
\begin{aligned}
cnt_j &= \lfloor \frac{y-mj}{a} \rfloor \\
&= \lfloor \frac{(q-j)m+r}{a} \rfloor
\end{aligned}
$$

令 $k=q-j$，则原式可化为

$$
\begin{aligned}
F(n,m,a,b) &= \sum\limits_{j=1}^{q} \lfloor \frac{(q-j)m+r}{a} \rfloor \\
&= \sum\limits_{k=0}^{q-1} \lfloor \frac{mk+r}{a} \rfloor \\
&= F(q,a,m,r)
\end{aligned}
$$

递归求解即可。

## 求解 $G$

同样的方法，先提取整数部分。

$$
\begin{aligned}
\sum\limits_{i=0}^{n-1} (\lfloor \frac{a}{m} \rfloor i + \lfloor \frac{b}{m} \rfloor)^2 &= \sum\limits_{i=0}^{n-1} (i^2 \lfloor \frac{a}{m} \rfloor ^2 + 2i \lfloor \frac{a}{m} \rfloor \lfloor \frac{b}{m} \rfloor + \lfloor \frac{b}{m} \rfloor ^2) \\
&= \frac{n(n-1)(2n-1)}{6} \lfloor \frac{a}{m} \rfloor ^2 + n(n-1) \lfloor \frac{a}{m} \rfloor \lfloor \frac{b}{m} \rfloor + n \lfloor \frac{b}{m} \rfloor ^2
\end{aligned}
$$

记 $a'=a \bmod m,b'=b \bmod m$。根据完全平方公式，剩余部分还要算上交叉项，即

$$
\begin{aligned}
&G(n,m,a',b') + 2\sum\limits_{i=0}^{n-1} (\lfloor \frac{a}{m} \rfloor i + \lfloor \frac{b}{m} \rfloor) \lfloor \frac{a'i+b'}{m} \rfloor \\
&= G(n,m,a',b') + 2\lfloor \frac{a}{m} \rfloor H(n,m,a',b') + 2\lfloor \frac{b}{m} \rfloor F(n,m,a',b')
\end{aligned}
$$

以下讨论 $0 \le a,b < m$ 的情况。将原式的平方用恒等式拆开。

$$
\begin{aligned}
G(n,m,a,b) &= \sum\limits_{i=0}^{n-1} \lfloor \frac{ai+b}{m} \rfloor ^2 \\
&= \sum\limits_{i=0}^{n-1} \sum\limits_{j=1}^{\lfloor \frac{ai+b}{m} \rfloor} (2j-1)
\end{aligned}
$$

不难发现，第 $j$ 行每一个整点的贡献为 $(2j-1)$。沿用上面的 $cnt_j$，令 $k=q-j$，则 $j=q-k$，可得

$$
\begin{aligned}
G(n,m,a,b) &= \sum\limits_{j=1}^{q} cnt_j \times (2j-1) \\
&= \sum\limits_{k=0}^{q-1} (2(q-k)-1) \lfloor \frac{mk+r}{a} \rfloor \\
&= (2q-1) \sum\limits_{k=0}^{q-1} \lfloor \frac{mk+r}{a} \rfloor - 2 \sum\limits_{k=0}^{q-1} k \lfloor \frac{mk+r}{a} \rfloor \\
&= (2q-1)F(q,a,m,r) - 2H(q,a,m,r)
\end{aligned}
$$

## 求解 $H$

同理，先拆出整数部分。

$$
\sum\limits_{i=0}^{n-1} (\lfloor \frac{a}{m} \rfloor i^2 + \lfloor \frac{b}{m} \rfloor i) = \frac{n(n-1)(2n-1)}{6} \lfloor \frac{a}{m} \rfloor + \frac{n(n-1)}{2} \lfloor \frac{b}{m} \rfloor
$$

剩余部分为 $H(n,m,a \bmod m,b \bmod m)$。

以下讨论 $0 \le a,b < m$ 的情况。沿用刚刚的方法，不难发现，第 $j$ 行从左到右每个整点的贡献构成首项为 $n-cnt_j$，末项为 $n-1$，公差为 $1$ 的等差数列，化简式子后可得

$$
H(n,m,a,b) = \frac{(2n-1)F(q,a,m,r) - G(q,a,m,r)}{2}
$$