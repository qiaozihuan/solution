模拟赛遇到了删边最短路的弱化版。强化版：CF1163F。

这道题某条边加 $2$，使得最短路加 $1$，那么最短路肯定是不经过这条边的，可以看做把这条边删掉。问题转化为：求有哪些边删掉能使得最短路加 $1$。并且删掉的边还必须是 $1\sim n$ 最短路上的边，否则最短路是肯定不会变的。

然后我们拉出 $1\sim n$ 上的某条最短路（设它的边集是 $E$），对于每条边 $(u,v,w)$ 这样考虑：删掉这条边 $(u,v,w)$ 的最短路等于 $E$ 中 $1\sim u$ 路径上任取一点 $u'$，$E$ 中 $v\sim n$ 路径上任取一点 $v'$，从 $u'$ 到 $v'$ 不经过 $E$ 中的边的最短路的最小值。形式化地，设 $\operatorname{dis}(u,v)$ 为 $u\sim v$ 的最短路，$1\sim n$ 最短路依次经过点 $a_1,a_2,\dots,a_k$，其中 $a_j=u$，$a_{j+1}=v$。则最短路为：

$$ans_j=\min\limits_{1\le i\le j}\min\limits_{j<i'\le k}(\operatorname{dis}(1,a_i)+\operatorname{dis}(a_i,a_{i'})+\operatorname{dis}(a_{i'},n))$$

这个式子看起来混乱邪恶，我们考虑枚举 $a_i\sim a_{i'}$ 最短路上的某一条边 $(u,v,w)$ 作为代表元。不妨设我们从 $u$ 走到 $v$，经过它的最短路显然为 $\operatorname{dis}(1,u)+\operatorname{dis}(v,n)+w$。我们考虑这么一件事情：设 $1\sim u$ 的某条最短路和 $E$ 最早在 $x$ 处分岔；反着来，$n\sim v$ 的某条最短路和 $E$ 最早在 $y$ 处分叉，则 $\operatorname{dis}(1,u)+\operatorname{dis}(v,n)+w$ 可以作为删掉 $E$ 中 $x$ 到 $y$ 的所有边的答案，用区间取 min 区间求 min 线段树处理。如果对每个点 $u$ 求出 $x_u$ 和 $y_u$ 就 OK 了。

怎么求呢？直接在最短路树上递推即可。具体地，对于每个在 $1\sim n$ 最短路上的点 $s$，初始 $x_s=y_s=s$。求 $x$ 从 $1$ 开始跑最短路，求 $y$ 从 $n$ 开始跑最短路。从 $u$ 转移到 $v$ 时直接继承即可。

[这是代码。](https://www.luogu.com.cn/paste/x0l6jl1k)
