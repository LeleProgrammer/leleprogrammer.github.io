---
title: 【学习笔记】闵可夫斯基和
date: 2026-12-08 21:54:34
updated: 2026-12-08 21:54:34
tags: [OI, 计算几何, 闵可夫斯基和]
categories: [OI, 学习笔记]
---

# 「闵可夫斯基和」学习笔记

## 求解闵可夫斯基和

模板代码可以这么写，参考了 AI 的一些写法。

```cpp
// 象限
inline int calc(const node& a) {
    if (a.x>=0 && a.y>=0) return 1;
    else if (a.x<0 && a.y>=0) return 2;
    else if (a.x<0 && a.y<=0) return 3;
    else return 4;
}

// 极角排序，从 x 轴正半轴开始，逆时针转一圈
inline bool cmp(const node& a,const node& b) {
    int pa=calc(a),pb=calc(b);
    if (pa!=pb) return pa<pb;
    else return a.y*b.x<b.y*a.x;
}

// a, b 是两个凸包，保存的是位置向量，逆时针排序
// 返回的闵可夫斯基和保存的也是位置向量
inline vector<node> minkowski(vector<node> a,vector<node> b) {
    vector<node> sum; // 保存闵可夫斯基和
    // 找到最底部的点，相同高度则找最左边的
    // 使用 rotate 循环移位，将找到的点置换到首位
    int mn=0;
    _rep(i,1,(int)a.size()-1) if (a[i].y<a[mn].y || (a[i].y==a[mn].y && a[i].x<a[mn].x)) mn=i;
    rotate(a.begin(),a.begin()+mn,a.end());
    mn=0;
    _rep(i,1,(int)b.size()-1) if (b[i].y<b[mn].y || (b[i].y==b[mn].y && b[i].x<b[mn].x)) mn=i;
    rotate(b.begin(),b.begin()+mn,b.end());
    // 接下来要考虑的是边向量，把第一个点再加入到尾部，可以防止最后一条边漏算
    a.emplace_back(a.front());
    b.emplace_back(b.front());
    int i=0,j=0;
    sum.emplace_back(a[i]+b[j]);
    while (i<=a.size()-2 && j<=b.size()-2) {
        // 极角相同则同时移动，否则极角小的进行移动
        if (!cmp(a[i+1]-a[i],b[j+1]-b[j]) && !cmp(b[j+1]-b[j],a[i+1]-a[i])) i++,j++;
        else if (cmp(a[i+1]-a[i],b[j+1]-b[j])) i++;
        else j++;
        sum.emplace_back(a[i]+b[j]);
    }
    while (i<=a.size()-2) sum.emplace_back(a[++i]+b[j]);
    while (j<=b.size()-2) sum.emplace_back(a[i]+b[++j]);
    // a[0]+b[0] 和最后的重复了，需要去掉
    sum.pop_back();
    return sum;
}
```