## 题意

给定一个序列和一个区间序列，$Q$ 次询问区间序列的一个区间 $[l,r]$，问这里面的区间包含 $k$ 的个数最大值。

要求线性空间。

## 思路

考虑对区间序列分块。

对于散块，我们发现有 $O(n \sqrt n)$ 次查询区间 $k$ 的个数，离线到 $k$ 上使用 $O(\sqrt n) - O(1)$ 的分块平衡即可。

对于整块，先逐块处理一下，这个时候相当于是对一个整块的全局询问，我们考虑先把完全包含的区间去掉，这样一来我们的左右端点一定分别单调了。我们考虑双指针，先动左端点，再动右端点，并在移动右端点的同时对新来的值更新其出现次数的最大值。

注意卡常，我的区间序列的块长是 $750$，用来平衡的分块块长是 $512$ 并用位运算定块。

时间 $O(n \sqrt n)$，空间线性。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Yukina{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    } 
    int n,m,Q;
    int a[200005];
    int L[200005],R[200005];
    const int B=750,N=200000;
    int st[N+5],ed[N+5],id[N+5],cnt;
    void build(){
        for(int i=1;i<=m;i+=B){
            st[++cnt]=i,ed[cnt]=min(i+B-1,m);
            for(int j=i;j<=ed[cnt];j++)id[j]=cnt;
        }
    }
    struct query{
        int l,r,k,id;
    }q[200005];
    int ans[200005];
    struct node{
        int l,r,id;
    };
    vector<node>vec[200005];//对应 k，以及区间的区间
    vector<int>val[200005];
    const int B1=512;
    struct Block1{
        int pre[300005],sum[405];
        void add(int pos,int val){
            for(int i=pos;(i>>9)==(pos>>9);i++)pre[i]+=val;
            for(int i=(pos>>9);i<=400;i++)sum[i]+=val;
        }
        int ask(int l,int r){
        	if((l-1)>>9)return pre[r]+sum[(r>>9)-1]-pre[l-1]-sum[((l-1)>>9)-1];
            return pre[r]+sum[(r>>9)-1]-pre[l-1];
        }
    }T1;
    void solve1(){//散块查询
        for(int i=1;i<=n;i++){
            for(int j:val[i])T1.add(j,1);
            for(node p:vec[i])for(int k=p.l;k<=p.r;k++)ans[p.id]=max(ans[p.id],T1.ask(L[k],R[k]));
            for(int j:val[i])T1.add(j,-1);
		}
    }
    struct Range{
        int l,r;
        bool operator<(const Range &a)const{
            if(l==a.l)return r>a.r;
            return l<a.l;
        }
    }tmp[200005];
    int maxx[N+5],p[N+5];
    void calc(int pos){//逐一个整块
        int tot=0;
        for(int i=st[pos];i<=ed[pos];i++)tmp[++tot]={L[i],R[i]};
        sort(tmp+1,tmp+1+tot);
        int now=0;
        for(int i=1;i<=tot;i++)if(!now||tmp[i].r>tmp[now].r)tmp[++now]=tmp[i];
        tot=now;
        memset(maxx,0,sizeof maxx),memset(p,0,sizeof p);
        int L=1,R=0;
        for(int i=1;i<=tot;i++){
            while(L<tmp[i].l)--p[a[L]],++L;
            while(R<tmp[i].r){
                ++p[a[++R]];
                maxx[a[R]]=max(maxx[a[R]],p[a[R]]);
            }
        }
        for(int i=1;i<=Q;i++)if(pos>id[q[i].l]&&pos<id[q[i].r])ans[i]=max(ans[i],maxx[q[i].k]);
    }
    signed main(){
        n=read(),m=read(),Q=read();
        for(int i=1;i<=n;i++)a[i]=read();
        for(int i=1;i<=m;i++)L[i]=read(),R[i]=read();
        build();
        for(int i=1;i<=Q;i++)q[i].l=read(),q[i].r=read(),q[i].k=read(),q[i].id=i;
        for(int i=1;i<=Q;i++){//先摊到散块上
            if(id[q[i].l]==id[q[i].r])vec[q[i].k].push_back({q[i].l,q[i].r,i});
            else vec[q[i].k].push_back({q[i].l,ed[id[q[i].l]],i}),vec[q[i].k].push_back({st[id[q[i].r]],q[i].r,i});
        }
        for(int i=1;i<=n;i++)val[a[i]].push_back(i);
		solve1();
        for(int i=1;i<=cnt;i++){
			calc(i);
		}
        for(int i=1;i<=Q;i++)cout<<ans[i]<<"\n";
        return 0;
    }
}
signed main(){
    Yukina::main();
    return 0;
}
```
