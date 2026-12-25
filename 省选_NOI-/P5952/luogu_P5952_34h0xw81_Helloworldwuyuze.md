# P5952 [POI2018] 水箱

## Description

给定一个 $n\times m$ 的网格，每两个网格之间有一堵墙分隔。墙的高度为 $h_i$，四周的墙无穷高。求最高水位为 $H$ 时整个网格可能的状态数，对 $10^9+7$ 取模。

## Solution

首先注意到 $1\le H\le 10^9$，这很不好，但是 $n\times m\le 5\times 10^5$，因此可以离散化。考虑我们从低到高一层层填水，中间断层的就一下子填完，那么一定是一堆小的联通块不断合并的过程。因此，很容易联想到并查集。我们考虑使用并查集维护联通块，并且开两个数组 $\text{ans,comdep}$ 分别表示该联通块在 $\text{comdep}$ 的高度时刚好合并，并且这个高度的答案为 $\text{ans}$。值得注意的是，相同的联通块在不同高度的答案是不一样的。因为可能整个水位同时提高，这样的答案就会 $+1$（例如一个格子，它在 $H=1$ 时 $\text{ans}=2$，但是在 $H=21$ 时 $\text{ans}=22$）。记录这个 $\text{comdep}$ 就是方便下次再合并它的时候统计它的答案。

现在考虑如何合并两个联通块。对于联通块 $x$ 和 $y$，显然在高度小于合并高度的时候，它们互不影响，根据乘法原理，很容易得知在高度小于合并高度时它们的答案是 $(\text{ans}_x+dep-\text{comdep}_x)$ $\times$ $(\text{ans}_y+dep-\text{comdep}_y)$。然后再把 $\text{comdep}$ 设成当前高度，我们就合并完了。

注意，这里的记录方式有很多种。我用的是不记录在刚好合并的高度上的那一个答案，而是只记录它们的乘机。这样可以最大地减小代码复杂度。大家注意一下这里的统计细节。

## Code

```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
#include<queue>
#include<stack>
#include<algorithm>
#include<map>

#include<bitset>
#include<set>

#include<deque>
#include<cassert>
#include<cstdlib>
#include<cmath>
#include<ctime>
#include<vector>

#define fi first
#define se second
#define pb push_back
#define mk make_pair
#define DBG cerr << __LINE__ << ' ' << __FUNCTION__ << endl

#define DRE default_random_engine
#define UID uniform_int_distribution
#define y0 Y0
#define y1 Y1

#define pi acos(-1)
#define eps (1e-8)

using namespace std;

#define int long long
const int INF = 0x3f3f3f3f;
typedef pair<int,int> PII;
typedef pair<int,PII> PIII;
const int N = 1e6 + 10;
const int M = 5e5 + 10;
const int MOD = 1e9 + 7;

struct edge{
    PII u,v;
    int h;
}e[N];
int fa[N], a[N], n, m, idx, ans[N], comdep[N], H;

int Hash(int x,int y){ return (x-1)*m+y;}
int find(int x){ return fa[x]==x?fa[x]:fa[x]=find(fa[x]);}

bool cmp(edge x,edge y){
	return x.h<y.h;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
    cin>>n>>m>>H;
    for(int i=1;i<=n;++i)
        for(int j=1;j<m;++j)    ++idx, cin>>e[idx].h, e[idx].u=mk(i,j), e[idx].v=mk(i,j+1), a[idx]=e[idx].h+1;
    for(int i=1;i<n;++i)
        for(int j=1;j<=m;++j)   ++idx, cin>>e[idx].h, e[idx].u=mk(i,j), e[idx].v=mk(i+1,j), a[idx]=e[idx].h+1;
    sort(a+1,a+1+idx);
    int tot=unique(a+1,a+1+idx)-a-1;
    sort(e+1,e+1+idx,cmp);
    for(int i=1;i<=n;++i)
        for(int j=1;j<=m;++j){
            int x=Hash(i,j);
            fa[x]=x, ans[x]=1; comdep[x]=1;
        }
    int j=1;
    for(int i=1;i<=tot;++i){
        if(a[i]>H)  break;
        while(e[j].h<a[i]&&j<=idx){
            int x=Hash(e[j].u.fi,e[j].u.se), y=Hash(e[j].v.fi, e[j].v.se);
            int fx=find(x), fy=find(y);
            if(fx==fy){ ++j; continue;}
            fa[fy]=fx;
            ans[fx]=((ans[fx]+(a[i]-comdep[fx]))%MOD*(ans[fy]+(a[i]-comdep[fy]))%MOD)%MOD;
            comdep[fx]=a[i];
            ++j;
        }
    }
    int sum=1;
    for(int i=1;i<=n;++i)
        for(int j=1;j<=m;++j){
            int x=Hash(i,j);
            if(find(x)==x)  sum=(sum*(ans[x]+H+1-comdep[x])%MOD)%MOD;
        }
    cout<<sum<<endl;
	return 0;
}
```
