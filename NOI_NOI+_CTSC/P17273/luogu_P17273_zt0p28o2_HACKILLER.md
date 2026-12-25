# 题解：P17273 [eJOI 2026] Automata
## 前言
模拟赛 T1，场切了，然后结束之后发现半个机房都切了，点开难度一看~~居然~~有紫，~~遂来水一发题解~~。

再点开 eJOI 的排行榜，发现半个机房都 Au 了，~~机房人均 Au 这一块~~。
## 思路
首先要观察出一个性质，只要 $2$ 个机器人能通过**任意**的程序走到一起，那么它们**大概率**能在固定的程序下走到一起。说了一句废话，嗯对。

考虑这是为什么，不妨从 $k=2$ 入手。容易发现如果一个机器人在峰顶（即左右都比它小），那么一直进行 max 操作可以让另一个机器人也达到峰顶，接着一直做 min 操作，以此类推即可。

于是你愉快的提交了一发，发现 WA 了。

接下来找反例。两个机器人不能走到同一个位置当且仅当如下情况：
![](https://cdn.luogu.com.cn/upload/image_hosting/yfcskzzh.png)
~~美术不及格见谅。~~

- 如果一开始取 max，那么 $4$ 号点的小人就会移动到 $5$ 号点，后面无论怎么取都不可能往左走了，全剧终。
- 如果一开始取 min，那么 $3$ 号点的小人就会移动到 $2$ 号点，后面无论怎么取都不可能往右走了，全剧终。

所以我们需要特判这种情况，特判是容易的，具体见代码。

这题细节较多，~~建议多写几遍~~。
## 代码
```cpp
//#include "automata.h"
#include<bits/stdc++.h>
//Things will always be better, just let time play
using namespace std;
#define HACKILLER_JBLX ios::sync_with_stdio(false),cin.tie(0)
#define mem(a,val) memset(a,val,sizeof(a))
//#define int long long
#define ull unsigned long long
#define db double
#define pii pair<int,int>
#define vc vector
#define pb push_back
#define ls x<<1
#define rs x<<1|1
template<class T>
inline void chkmx(T &a,const T &b){
    if(a < b) a = b;
}
template<class T>
inline void chkmn(T &a,const T &b){
    if(a > b) a = b;
}
int n,p[200050],l[200050],r[200050],rl[200050],rr[200050];

void initialize(vc<int> PPP){
	n = PPP.size();
	for(int i = 0;i < n;++i) p[i] = PPP[i];
	r[n-1] = rl[n-1] = n-1,rl[0] = -1,rr[n-1] = n;
    for(int i = 1;i <= n-1;++i){
    	if(i == n-1 && p[i] != p[i-1]) l[i] = l[i-1];
    	else if(i < n-1 && (p[i-1] < min(p[i],p[i+1]) || p[i-1] > max(p[i],p[i+1]))) l[i] = l[i-1];
        else l[i] = i,rr[i] = i;
    }
    for(int i = n-2;i >= 0;--i){
        if(i == 0 && p[i] != p[i+1]) r[i] = r[i+1];
        else if(i >= 0 && (p[i+1] < min(p[i-1],p[i]) || p[i+1] > max(p[i-1],p[i]))) r[i] = r[i+1];
        else r[i] = i,rl[i] = i;
    }
    for(int i = n-2;i >= 1;--i){
        if(rr[i] == 0) rr[i] = rr[i+1];
    }
    for(int i = 1;i <= n-2;++i){
        if(rl[i] == 0) rl[i] = rl[i-1];
    }
}
bool exists_program(vc<int> x){
    int a = x[0],b = x.back();
    if(r[a] < l[b]) return false;
	if(p[a] < p[a+1] && p[b] < p[b-1]) return true;
	if(p[a] > p[a+1] && p[b] > p[b-1]) return true;
    if(r[a] >= b || l[b] <= a) return true;
    if(l[a] > rl[a] || r[b] < rr[b]) return true;
    if((rl[a] >= 0 && a-rl[a] <= b-rl[b]) && (rr[b] < n && rr[b]-b <= rr[a]-a)) return false;
    return true;
}
```
