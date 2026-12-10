---
title: 【学习笔记】一般图最大匹配
date: 2026-12-10 20:29:56
updated: 2026-12-10 20:29:56
tags: [OI, 一般图最大匹配]
categories: [OI, 学习笔记]
---

简单记录一下模板题的笔记。

```cpp
int n,m;
int p[N];
int cat[N]; // -1: 未分类，0: 偶点，1: 奇点
int mat[N]; // 点 u 与 mat[u] 匹配
int fa[N]; // 父节点
int vis[N],idx;

inline int find(int x) {
    return (p[x]==x)?p[x]:(p[x]=find(p[x]));
}

// 暴力往前跳，找 LCA
inline int lca(int u,int v) {
    ++idx;
    while (u) {
        if (!cat[u]) vis[u]=idx;
        // 此时结构形如：... =匹配= V =非匹配= V' =匹配= u
        // 所以，先跳 mat 再跳 fa
        u=find(fa[mat[u]]);
    }
    while (vis[v]!=idx) v=find(fa[mat[v]]);
    return v;
}

inline void bfs(int st) {
    st=find(st);
    cat[st]=0;
    queue<int> q;
    q.emplace(st);
    auto merge=[&](int u,int v,int g) {
        while (find(u)!=find(g)) {
            // 此时结构应为：b =非匹配= a =匹配= u =非匹配= v
            // v 是链闭合成环处
            int a=mat[u];
            int b=fa[a];
            fa[u]=v;
            // 防止过早将旧花合并到新花
            if (find(u)==u) p[u]=g;
            if (find(a)==a) p[a]=g;
            if (cat[a]==1) { // 奇点改为偶点并入队
                cat[a]=0;
                q.emplace(a);
            }
            u=b,v=a;
        }
    };
    while (!q.empty()) {
        int u=q.front(); q.pop();
        _graph(i,u) {
            int v=e[i];
            // 搜到同一朵花，或者已匹配边，或者奇点，则跳过
            if (find(u)==find(v) || mat[u]==v || cat[v]==1) continue;
            if (!cat[v]) { // 未分类，这里可以形成花
                int anc=lca(u,v);
                merge(u,v,anc);
                merge(v,u,anc);
            } else { // 已分类，更新 fa
                fa[v]=u;
                if (!mat[v]) { // 偶点，完成增广
                    while (v) {
                        int a=fa[v];
                        int b=mat[a];
                        mat[a]=v;
                        mat[v]=a;
                        v=b;
                    }
                    return;
                } else { // 奇点，入队的是它的匹配点
                    cat[v]=1;
                    cat[mat[v]]=0;
                    q.emplace(mat[v]);
                }
            }
        }
    }
}

int main() {
    Graph::init_graph();
    read(n,m);
    while (m--) {
        int a,b;
        read(a,b);
        add(a,b),add(b,a);
    }
    _rep(i,1,n) if (!mat[i]) {
        // bfs 前需要初始化各数组
        _rep(i,1,n) p[i]=i,cat[i]=-1,fa[i]=0;
        bfs(i);
    }
    int ans=0;
    _rep(i,1,n) ans+=!!mat[i];
    writeln(ans>>1);
    _rep(i,1,n) writesp(mat[i]);
    return 0;
}
```