看到加边和在线，果断想到用 LCT 来做。

做过动态割边和割点，看到是个动态图，就想到用 LCT 和圆方树来做。

简单链修改和动态割点，连通就把树上经过这条链的所有点连到一个方点上来，这样均摊复杂度是对的，一只 log，非常小清新。

```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#include<cstring>
#include<map>
#include<queue>
#define rep(a,b,c) for(int a=b;a<=c;a++)
#define a_all a.begin(),a.end()
using namespace std;
typedef long long ll;
#define int long long
#define i inline
int n,m,lastans;
int op,a,b;
namespace hikari {
      const int N = 5e5+10;
      struct node {
           int p,v,sum,tag,pp,siz;
           int s[2];
      } tr[N<<1];
      #define fa(x) tr[x].p
      #define lc(x) tr[x].s[0]
      #define rc(x) tr[x].s[1]
      #define ntrt(x) lc(fa(x))==x||rc(fa(x))==x
      i void pm(int x) { tr[x].v=tr[x].sum=0; tr[x].pp=1; }
      i void pushup(int x) {
          tr[x].sum=tr[lc(x)].sum+tr[rc(x)].sum+tr[x].v; 
          tr[x].siz=tr[lc(x)].siz+tr[rc(x)].siz+1;
      }
      i void pushdown(int x) {
            if(tr[x].tag) {
                  swap(lc(x),rc(x));
                  tr[lc(x)].tag^=1;
                  tr[rc(x)].tag^=1;
                  tr[x].tag=0;
            }
            if(tr[x].pp) {
                   pm(lc(x)); pm(rc(x));
                   tr[x].pp=0;
            }
      }
      i void pushall(int x) { if(ntrt(x)) { pushall(fa(x)); } pushdown(x); }
      i void rotate(int x) {
            int y=fa(x),z=fa(y);
            int k= rc(y)==x;
            if(ntrt(y)) tr[z].s[rc(z)==y]=x;
            fa(x)=z;
            tr[y].s[k]=tr[x].s[k^1];
            fa(tr[x].s[k^1])=y;
            tr[x].s[k^1]=y;
            fa(y)=x;
            pushup(y); pushup(x);
      }
      i void splay(int x) {
            pushall(x);
            while(ntrt(x)) {
                 int y=fa(x),z=fa(y);
                 if(ntrt(y)) rotate(rc(y)==x^rc(z)==y?x:y);
                 rotate(x);
            }
      }
      i void access(int x) {
            int y=0;
            while(x) {
                  splay(x);
                  rc(x)=y;
                  pushup(x);
                  y=x; x=fa(x);
            }
      }
      i void mkrt(int x) { access(x); splay(x); tr[x].tag^=1; }
      i void split(int x,int y) { mkrt(x); access(y); splay(y); }
      inline int fdrt(int x) {
            access(x);
            splay(x);
            while(lc(x)) pushdown(x),x=lc(x);
            splay(x);
            return x;
      }
      i void link(int x,int y) { mkrt(x); if(fdrt(y)!=x) { fa(x)=y; } }
      i void cut(int x,int y) { mkrt(x); if(fdrt(y)==x&&fa(y)==x&&!lc(y)) { rc(x)=fa(y)=0; pushup(x);} }
      
      int stk[N<<1],top=0,fp=n;
      i void dfs(int x) {
            if(!x) return;
            pushdown(x);
            dfs(lc(x));
            stk[++top]=x;
            dfs(rc(x));
      }
      #undef i
      inline void make(int x,int y) {
             split(x,y);
             if(tr[y].siz<=2) return;
             top=0; dfs(y);
             rep(i,1,top-1) cut(stk[i],stk[i+1]);
             ++fp;
             rep(i,1,top) link(stk[i],fp);
      }
}
using namespace hikari;
inline void decode(int &x)
{
	x^=lastans%n;
	if (x>n)x%=n;
	if (!x)x=1;
}
signed main() {
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    fp=n;
    rep(i,1,m) {
         cin>>op>>a>>b;
         decode(a); decode(b);
         if(op==1) {
              mkrt(a);
              if(fdrt(b)!=a) link(a,b);
              else
                    make(a,b);
         } else if(op==2) {
              splay(a);
              tr[a].v+=b;
         } else {
               mkrt(a);
               if(fdrt(b)==a) split(a,b),cout<<tr[b].sum<<endl,lastans=tr[b].sum,pm(b);
               else cout<<0<<endl,lastans=0;
         }
    }
    return 0;
}
```
