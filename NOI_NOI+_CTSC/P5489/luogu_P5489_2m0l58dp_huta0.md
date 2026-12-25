注意到有加边操作，所以用 LCT 来做。

割边很好处理，每次加边看看这条边两端点是否在树上已经连通了，如果连通，那么在这条边两端点的链上所有边都不会是割边了，否则直接加边即可。

割点有点不怎么好处理，考虑圆方树，每次加边看看这条边两端点是否连通了，若是那么连到方点上，否则直接加边，具体操作可以看看代码。
```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#include<cstring>
#include<unordered_map>
#include<map>
#include<cmath>
#define rep(a,b,c) for(int a=b;a<=c;a++)
#define drep(a,b,c) for(int a=b;a>=c;a--)
#define a_all a.begin(),a.end()
using namespace std;
typedef long long ll;
int n,m,op,a,b,lst;
const int N = 3e5+10;
namespace hikari {
      struct node {
            int p,v,sum,tag,add;
            int s[2];
      } tr[2*N];
      #define fa(x) tr[x].p
      #define lc(x) tr[x].s[0]
      #define rc(x) tr[x].s[1]
      #define ntrt(x) lc(fa(x))==x||rc(fa(x))==x
      void pk(int x) { tr[x].v=0; tr[x].sum=0; tr[x].add=1; }
      void pushup(int x) { tr[x].sum=tr[lc(x)].sum+tr[rc(x)].sum+tr[x].v; }
      void pushdown(int x) {
            if(tr[x].add) {
                  pk(lc(x));
                  pk(rc(x));
                  tr[x].add=0;
            }
            if(tr[x].tag) {
                  swap(lc(x),rc(x));
                  tr[lc(x)].tag^=1;
                  tr[rc(x)].tag^=1;
                  tr[x].tag=0;
            }
      }
      void pushall(int x) {
            if(ntrt(x)) pushall(fa(x));
            pushdown(x);
      }
      void rotate(int x) {
             int y=fa(x),z=fa(y);
             int k= rc(y)==x;
             if(ntrt(y))
                   tr[z].s[rc(z)==y]=x;
             fa(x)=z;
             tr[y].s[k]=tr[x].s[k^1];
             fa(tr[x].s[k^1])=y;
             tr[x].s[k^1]=y;
             fa(y)=x;
             pushup(y); pushup(x);
      }
      void splay(int x) { 
             pushall(x);
             while(ntrt(x)) {
                   int y=fa(x),z=fa(y);
                   if(ntrt(y)) rotate(rc(z)==y^rc(y)==x?x:y);
                   rotate(x);
             }
      }
      void access(int x) {
             int y=0;
             while(x) {
                    splay(x);
                    rc(x)=y;
                    pushup(x);
                    y=x; x=fa(x);
             }
      }
      void mkrt(int x) {
             access(x);
             splay(x);
             tr[x].tag^=1;
      }
      inline int fdrt(int x) {
             access(x);
             splay(x);
             while(lc(x)) pushdown(x),x=lc(x);
             splay(x);
             return x;
      }
      void split(int x,int y) {
             mkrt(x);
             access(y);
             splay(y);
      }
      void link(int x,int y) { 
             mkrt(x);
             if(fdrt(y)!=x) fa(x)=y;
      }
      void cut(int x,int y) {
             mkrt(x);
             if(fdrt(y)==x&&fa(y)==x&&!lc(y))
                  rc(x)=fa(y)=0,pushup(x);
      }
};
namespace tairitsu {
      struct node {
            int p,v=1,sum,tag;
            int s[2];
      } tr[2*N];
      #define fa(x) tr[x].p
      #define lc(x) tr[x].s[0]
      #define rc(x) tr[x].s[1]
      #define ntrt(x) lc(fa(x))==x||rc(fa(x))==x
      void pushup(int x) { tr[x].sum=tr[lc(x)].sum+tr[rc(x)].sum+tr[x].v; }
      void pushdown(int x) {
            if(tr[x].tag) {
                  swap(lc(x),rc(x));
                  tr[lc(x)].tag^=1;
                  tr[rc(x)].tag^=1;
                  tr[x].tag=0;
            }
      }
      void pushall(int x) {
            if(ntrt(x)) pushall(fa(x));
            pushdown(x);
      }
      void rotate(int x) {
             int y=fa(x),z=fa(y);
             int k= rc(y)==x;
             if(ntrt(y))
                   tr[z].s[rc(z)==y]=x;
             fa(x)=z;
             tr[y].s[k]=tr[x].s[k^1];
             fa(tr[x].s[k^1])=y;
             tr[x].s[k^1]=y;
             fa(y)=x;
             pushup(y); pushup(x);
      }
      void splay(int x) { 
             pushall(x);
             while(ntrt(x)) {
                   int y=fa(x),z=fa(y);
                   if(ntrt(y)) rotate(rc(z)==y^rc(y)==x?x:y);
                   rotate(x);
             }
      }
      void access(int x) {
             int y=0;
             while(x) {
                    splay(x);
                    rc(x)=y;
                    pushup(x);
                    y=x; x=fa(x);
             }
      }
      void mkrt(int x) {
             access(x);
             splay(x);
             tr[x].tag^=1;
      }
      inline int fdrt(int x) {
             access(x);
             splay(x);
             while(lc(x)) pushdown(x),x=lc(x);
             splay(x);
             return x;
      }
      void split(int x,int y) {
             mkrt(x);
             access(y);
             splay(y);
      }
      void link(int x,int y) { 
             mkrt(x);
             if(fdrt(y)!=x) fa(x)=y;
      }
      void cut(int x,int y) {
             mkrt(x);
             if(fdrt(y)==x&&fa(y)==x&&!lc(y))
                  rc(x)=fa(y)=0,pushup(x);
      }
      int num[2*N],top=0,pct=0;
      void dfs(int x) {
            if(!x) return;
            pushdown(x);
            dfs(lc(x));
            num[++top]=x;
            dfs(rc(x));
      }
      inline void init() {
            tr[pct].v=0;
            rep(i,1,top-1) cut(num[i],num[i+1]);
            rep(i,1,top) link(num[i],pct);
      }
};
inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9') {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x*f;
}
int fat[N];
inline int find(int x) { return fat[x]==x?x:fat[x]=find(fat[x]); }
inline void merge(int x,int y) { if(find(x)!=find(y)) fat[find(x)]=find(y); }
inline int cot(int x,int y) { return find(x)==find(y); }
signed main() {
      n=read(); m=read();
      tairitsu::pct=n;
      rep(i,1,n) fat[i]=i;
      rep(i,1,m) {
           op=read(); a=read(); b=read();
           a^=lst,b^=lst;
           if(op==1) {
                if(cot(a,b)) {
                    hikari::split(a,b),hikari::pk(b);
                    tairitsu::split(a,b);
                    if(tairitsu::tr[b].sum<=2) continue;
                    tairitsu::top=0;
                    tairitsu::dfs(b);
                    ++tairitsu::pct;
                    tairitsu::init();
                }
                else hikari::tr[i+n].v=1,hikari::link(a,i+n),hikari::link(i+n,b),tairitsu::link(a,b),merge(a,b);
           } else if(op==2) {
                if(!cot(a,b)) printf("-1\n");
                else {
                     hikari::split(a,b);
                     printf("%d\n",hikari::tr[b].sum);
                     lst=hikari::tr[b].sum;
                }
           } else if(op==3) {
                if(!cot(a,b)) cout<<-1<<endl;
                else {
                     tairitsu::split(a,b);
                     printf("%d\n",tairitsu::tr[b].sum);
                     lst=tairitsu::tr[b].sum;
                }
           }
      }
      
      return 0;
}
```
