# P5563 [Celeste-B] No More Running
## 题意概述
给定一棵树，对于每一个点，求在所有以该点为端点的路径中，权值在模 $p$ 意义下的最大值。
## 分析
看到题目要求的东西是与**树上路径权值相关**的，所以考虑点分治。  
若无特殊说明，以下叙述中的 $dis(u,v)$，皆为 在模 $p$ 意义下 $u$ 到 $v$ 路径的长度。  
和其他点分治题目一样，以一个点 $u$ 为端点的路径可以被分为两类：当 $u$ 作为重心时统计到的路径和当 $u$ 不作为重心时统计到的路径。  
对于第一种路径，直接取最大的 $dis(u,v)$ 就可以了。（因为权值肯定不超过 $p$）  
对于第二种路径，我们就需要考虑如何刻画“在模 $p$ 意义下”这个限制了。    
对于一条路径 $(u,v)$，它可以被分为 $(u,rt)$ 和 $(rt,v)$ 两个部分（$rt$ 指重心）。我们可以对 $dis(u,rt)+dis(rt,v)$ 和 $p$ 的大小关系就行分类讨论：  
对于 $dis(u,rt)+dis(rt,v) \lt p$ 的 $v$，那么它对 $u$ 点答案的贡献为：
$$
dis(u,rt)+dis(rt,v)
$$  
对于 $dis(u,rt)+dis(rt,v) \ge p$ 的 $v$，那么它对 $u$ 点答案的贡献为：  
$$
dis(u,rt)+dis(rt,v)-p
$$
现在现在只剩下一个问题：“怎么快速找出符合条件的 $v$”。这可以考虑排序后用二分查找处理（代码所使用的方法）或STL大法。  
_**Talk is cheap,show me your code**_

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
using namespace std;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline int read(){
  register int x=0,f=1;
  char c=getchar();
  while(c<'0' || '9'<c) f=(c=='-')?-1:1,c=getchar();
  while('0'<=c && c<='9') x=(x<<1)+(x<<3)+c-'0',c=getchar();
  return x*f;
}
void write(int x){
  if(x>=10) write(x/10);
  putchar(x%10+'0');
}
typedef long long ll;
const int N=1e5+10;
int n,mod,ans[N];
struct Edge{int from,to,dis;}e[N<<1];
int num,h[N];
void add(int f,int t,int d){e[++num].from=h[f],e[num].to=t,e[num].dis=d,h[f]=num;}
int rt,sz[N],mxsz[N],sum=n;
bool vis[N];
void getsz(int u,int fa){
  sz[u]=1,mxsz[u]=0;
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(v==fa || vis[v]) continue;
    getsz(v,u);
    mxsz[u]=max(mxsz[u],sz[v]);
    sz[u]+=sz[v];
  }
  mxsz[u]=max(sum-sz[u],mxsz[u]);
  if(mxsz[u]<mxsz[rt])
    rt=u;
}

struct Node{
  int val,id;
  Node(int _val=0,int _id=0){val=_val,id=_id;}
}d[N];
bool cmp(Node a,Node b){return a.val<b.val;}
int dis[N],ed[N],rk[N],f[N],cnt,tot,lst;//d:所有的距离
inline int find(int x){return f[x]=(f[x]==x)?x:find(f[x]);}
void dfs(int u,int fa){
  d[++tot]=Node(dis[u],u);
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(v==fa || vis[v]) continue;
    dis[v]=(dis[u]+e[i].dis)%mod;
    dfs(v,u);
  }
}
int found(int x){//功能：找到第一个小于等于x的数
  int L=1,R=tot,mid,ans=-1;
  while(L<=R){
    mid=L+R>>1;
    if(d[find(mid)].val<=x){
      if(find(mid))
        ans=find(mid);
      L=mid+1;
    }
    else
      R=mid-1;
  }
  return ans==-1?0:d[ans].val;
}
void dfs1(int u,int fa,int p){//从d数组中删除/加回去
  f[rk[u]]=(p==1)?rk[u]:(rk[u]-1);
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(v==fa || vis[v]) continue;
    dfs1(v,u,p);
  }
}
void dfs2(int u,int fa){//统计答案
  ans[u]=max(ans[u],max((found(mod-dis[u]-1)+dis[u])%mod,(dis[u]+d[find(tot)].val)%mod));
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(v==fa || vis[v]) continue;
    dfs2(v,u);
  }
}
void calc(int u){
  cnt=tot=0;
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(vis[v]) continue;
    dis[v]=e[i].dis;
    dfs(v,u),ed[++cnt]=tot;
  }
  sort(d+1,d+tot+1,cmp);
  for(int i=1;i<=tot;i++) rk[d[i].id]=i;
  if(tot)
    ans[u]=max(ans[u],d[tot].val);
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(vis[v]) continue;
    dfs1(v,u,0);
    dfs2(v,u);
    dfs1(v,u,1);
  }
}
void slove(int u){
  vis[u]=true,calc(u);
  for(int i=h[u];i;i=e[i].from){
    int v=e[i].to;
    if(vis[v]) continue;
    sum=sz[v],rt=0;
    getsz(v,0);
    slove(rt);
  }
}
void init(){
  mxsz[0]=inf,d[0].val=0;
  for(int i=0;i<=n;i++) f[i]=i;
  sum=n;
}
int main()
{
  n=read(),mod=read();
  for(int i=1,u,v,w;i<n;i++) u=read(),v=read(),w=read(),add(u,v,w),add(v,u,w);
  getsz(1,0);
  slove(rt);
  for(int i=1;i<=n;i++)
    write(ans[i]),putchar('\n');
  return 0;
}

```
