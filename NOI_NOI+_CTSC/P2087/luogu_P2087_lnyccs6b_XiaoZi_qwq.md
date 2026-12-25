# P2087 GTY的人类基因组计划2
## 前言
本文全文约 $3500$ 字，文中做法并未用到 STL 和异或哈希的，请放心食用。
## 题意概述
本题要求区间和，同时限制**同种状态只进行一次贡献**，数据范围 $10^5$，带修。  
## 分析
区间和可以使用线段树维护。  
但难点在于如何实现同种状态只进行一次贡献，我们不妨把该点分为两部分：“怎么判断同种状态”和“怎么只做出一次贡献”。  
对于第一个问题：既然要判断状态是否相同，那就进行状态压缩，由于本题只需要快速查询和修改一个状态对应的值，可以考虑**哈希表**。  
由于每一次修改操作最多产生 $2$ 个新状态，所以空间复杂度是 $O(N)$ 的。   
对于第二个问题：我们只需要在修改时**判断因为当前修改产生和消失的状态是否做出过贡献，并维护其权值**。  
具体的，对于一个状态，它只有做出过贡献才会在线段树上被打标记，而且对于已经做出贡献的状态，它在被修改之前都会因为线段树上的懒标记而不会做出第二次贡献。所以，**一个位置的状态是否做出过贡献，可以通过线段树上该位置是否有懒标记来判断**。  
同时，由于本题情境的限制，**同一种状态不会同时出现在两个位置**，这使得本算法的正确性有了保障。  
因此我们只需要判断修改前后两个位置（这个人的初始位置和目的地)的四个状态是否做出过贡献，然后维护权值即可。  
注意：修改一个位置的权值时，要将该位置上的懒标记清零 **（叶子节点的懒标记也要清零）**    
_**Talk is cheap,show me your code**_

```cpp
#include<bits/stdc++.h>
#define ls (i<<1)
#define rs (i<<1|1)
using namespace std;
inline int read(){
  register int x=0;
  char c=getchar();
  while(c<'0' || '9'<c) c=getchar();
  while('0'<=c && c<='9') x=(x<<1)+(x<<3)+c-'0',c=getchar();
  return x;
}
const int N=2e5+10,MAXN=(N<<1);
typedef unsigned long long ull;
struct HashTable{
  inline int Hash(ull x){return x%MAXN;}
  int val[MAXN+10],nxt[MAXN+10],h[MAXN+10],tot;
  ull key[MAXN+10];
  int& operator [](const ull x){
    int u=Hash(x);
    for(int i=h[u];i;i=nxt[i])
      if(key[i]==x)
        return val[i];
     tot++,nxt[tot]=h[u],h[u]=tot,key[tot]=x;
     val[tot]=-1;//为了区别“已清零”和“新元素”两种情况
     return val[tot];
  }
}h;
int n,m,q,cnt[N],bel[N];
ull pw[N],a[N];
struct Tree{int l,r,val;bool done;}t[N<<2];
void push_up(int i){t[i].val=t[ls].val+t[rs].val;}
void push_down(int i){
  if(t[i].done){
    t[ls].val=t[rs].val=0;
    t[ls].done=t[rs].done=true;
    t[i].done=0;
  }
}
void build(int i,int l,int r){
  t[i].l=l,t[i].r=r;
  if(l==r)
    return;
  int mid=l+r>>1;
  build(ls,l,mid);
  build(rs,mid+1,r);
}
void add(int i,int x,int k){
  if(t[i].l==t[i].r){
    t[i].val+=k;
    t[i].done=false;//非常重要!!!
    return;
  }
  push_down(i);
  int mid=t[i].l+t[i].r>>1;
  if(x<=mid)
    add(ls,x,k);
  else
    add(rs,x,k);
  push_up(i);
}
void update(int i,int l,int r){
  if(l<=t[i].l && t[i].r<=r){
    t[i].done=true;
    t[i].val=0;
    return;
  }
  push_down(i);
  int mid=t[i].l+t[i].r>>1;
  if(l<=mid)
    update(ls,l,r);
  if(mid<r)
    update(rs,l,r);
  push_up(i);
}
bool check(int i,int x){//通过懒标记判断一个点是否做出过贡献
  if(t[i].done) return true;
  if(t[i].l==x && t[i].r==x) return false;
  int mid=t[i].l+t[i].r>>1;
  return x<=mid?check(ls,x):check(rs,x);
}
int query(int i,int l,int r){
  if(l<=t[i].l && t[i].r<=r)
    return t[i].val;
  push_down(i);
  int mid=t[i].l+t[i].r>>1;
  if(l>mid) return query(rs,l,r);
  if(mid>=r) return query(ls,l,r);
  return query(ls,l,r)+query(rs,l,r);
}
void slove(int x,int y){//处理修改操作(两个位置，四种状态)
  int u=bel[x];
  if(!check(1,u))
    add(1,u,-h[a[u]]);
  else
    h[a[u]]=0;
  if(!check(1,y))
    add(1,y,-h[a[y]]);
  else
    h[a[y]]=0;

  a[u]-=pw[x],a[y]+=pw[x],bel[x]=y;
  cnt[u]--,cnt[y]++;

  if(h[a[u]]==-1)
    h[a[u]]=cnt[u];
  if(h[a[y]]==-1)
    h[a[y]]=cnt[y];
  if(h[a[u]])
    add(1,u,h[a[u]]);
  if(h[a[y]])
    add(1,y,h[a[y]]);
}
void init(){
  pw[1]=a[1]=bel[1]=1;
  cnt[1]=n;
  for(int i=2;i<=n;i++)
    bel[i]=1,pw[i]=pw[i-1]*131,a[1]+=pw[i];
  build(1,1,m);
  t[1].done=1;
  add(1,1,h[a[1]]=n);
}
char opt[2];
int main()
{
  n=read(),m=read(),q=read();
  init();
  for(int i=1,x,y;i<=q;i++){
    scanf("%s",opt),x=read(),y=read();
    if(opt[0]=='C')
      slove(x,y);
    else{
      printf("%d\n",query(1,x,y));
      update(1,x,y);
    }
  }
  return 0;
}
```
