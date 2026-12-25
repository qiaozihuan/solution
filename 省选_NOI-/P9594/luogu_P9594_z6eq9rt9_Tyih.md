# Solution

按 $r$ 排序怎么不可以了？

首先把 $l,r,c$ 都离散化一下。

按照右端点 $r$ 排序，设 $f_i$ 表示选第 $i$ 个线段的最大权值和。有两种转移：

1. 新开一个连续段
2. 与之前同色的连续段拼接

可以维护三种类型的动态开点线段树：

1. 同色的一段区间内包含的线段权值总和。
2. 同色以某一位置为开头的段
3. 全局所有颜色以某一位置结尾的段

操作用线段树都是好维护的，分别转移即可。

复杂度 $\mathcal{O}(n \log n)$。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=2e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace Seg{
    struct Tree{
        int ls,rs;
        int pre,add;
        void tag(int d){
            pre+=d;add+=d;
        }
        #define ls(p) t[p].ls
        #define rs(p) t[p].rs
        #define pre(p) t[p].pre
        #define add(p) t[p].add
    }t[N*40];
    int cnt;
    void up(int p){pre(p)=max(pre(ls(p)),pre(rs(p)));}
    void down(int p){
        if(add(p)){
            if(!ls(p)) ls(p)=++cnt;
            if(!rs(p)) rs(p)=++cnt;
            t[ls(p)].tag(add(p));
            t[rs(p)].tag(add(p));
            add(p)=0;
        }
    }
    void update(int &p,int L,int R,int l,int r,int d){
        if(!p) p=++cnt;
        if(l<=L && R<=r)  return t[p].tag(d);
        down(p);
        int mid=(L+R)>>1;
        if(l<=mid) update(ls(p),L,mid,l,r,d);
        if(mid<r) update(rs(p),mid+1,R,l,r,d);
        up(p);
    }
    void update2(int &p,int L,int R,int x,int d){
        if(!p) p=++cnt;
        if(L==R)  return pre(p)=max(pre(p),d),void();
        down(p);
        int mid=(L+R)>>1;
        if(x<=mid) update2(ls(p),L,mid,x,d);
        else update2(rs(p),mid+1,R,x,d);
        up(p);
    }    
    int query(int p,int L,int R,int x){
        if(!p) return 0;
        if(L==R) return pre(p);
        int mid=(L+R)>>1,ans=add(p);
        if(x<=mid) ans+=query(ls(p),L,mid,x);
        else ans+=query(rs(p),mid+1,R,x);
        return ans;
    }
    int query_max(int p,int L,int R,int l,int r,int add){
        if(!p) return add;
        if(l<=L && R<=r) return pre(p)+add;
        int mid=(L+R)>>1;add+=add(p);
        int ans=0;
        if(l<=mid) ans=max(ans,query_max(ls(p),L,mid,l,r,add));
        if(mid<r) ans=max(ans,query_max(rs(p),mid+1,R,l,r,add));
        return ans;
    }
}
namespace H_H{
	int m,s[N],f[N];
    int tot,v[N];
    int tc,vc[N],bw[N];
	struct lin{
		int l,r,c,w;
	}a[N];
    int rt[N],rtt[N];
    vector<int> p[N];
	int main(){
		cin>>m;
		for(int i=1;i<=m;i++){
			cin>>a[i].l>>a[i].r>>a[i].c>>a[i].w;
            v[++tot]=a[i].l;
            v[++tot]=a[i].r;
            vc[++tc]=a[i].c;
            bw[i]=a[i].w;
		}
        sort(v+1,v+1+tot);
        tot=unique(v+1,v+1+tot)-v-1;
        sort(vc+1,vc+1+tc);
        tc=unique(vc+1,vc+1+tc)-vc-1;
        for(int i=1;i<=m;i++){
            a[i].l=lower_bound(v+1,v+1+tot,a[i].l)-v;
            a[i].r=lower_bound(v+1,v+1+tot,a[i].r)-v;
            a[i].c=lower_bound(vc+1,vc+1+tc,a[i].c)-vc;
            p[a[i].r].pb(i);
        }
		sort(a+1,a+1+m,[](const lin &xx,const lin &yy){
 			if(xx.r==yy.r) return xx.l>yy.l;
			return xx.r<yy.r;           
		});
		int ans=0;
        for(int i=1;i<=m;i++){
            int sum=Seg::query(rt[a[i].c],0,tot,a[i].l);
            f[i]=max(f[i],Seg::query_max(rtt[a[i].c],0,tot,0,a[i].l-1,0)+a[i].w);
            f[i]=max(f[i],Seg::query_max(rtt[0],0,tot,0,a[i].l-1,0)+sum+a[i].w);
            ans=max(ans,f[i]);
            Seg::update(rtt[a[i].c],0,tot,0,a[i].l,a[i].w);
            Seg::update2(rtt[a[i].c],0,tot,a[i].l,f[i]);
            Seg::update2(rtt[0],0,tot,a[i].r,f[i]);
            Seg::update(rt[a[i].c],0,tot,0,a[i].l,a[i].w);
        }
        cout<<ans<<"\n";
		return 0;
	}
}
int main(){	
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	IOS;H_H::main();
	return 0;
}
```
