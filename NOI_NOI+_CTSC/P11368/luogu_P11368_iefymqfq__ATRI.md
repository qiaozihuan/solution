警示后人：懒标记一定要下传，询问函数一定要有返回值！

卡常倒是不卡。

[P15325](https://www.luogu.com.cn/article/tt3hwhne) 和这题处理方法一样，都是把前缀最值的前缀和离线后变成吉司机线段树的历史和问题。

---

每次询问 $\sum\limits_{i=1}^x b_i$。

发现第 $T$ 时刻的 $b_i$ 实际上是 $1 \sim T$ 所有时刻状态下 $\max_{j \le i}a_j$ 的和。

于是我们考虑交换求和顺序，先处理某一时刻 $\sum\limits_{i=1}^x \max_{j \le i}a_j$，这东西就是前缀最大值的前缀和。

直接考虑离线扫描线，维护不同时刻下的 $\max_{j \le i}a_j$，扫到 $a_i$ 就是把维护的东西跟对应的时刻下 $a_i$ 的值 chkmax。原本询问前缀最大值的前缀和，就是查询对应时刻的单点历史和。

那么对于 $1 \sim T$ 所有时刻的 $\sum\limits_{i=1}^x \max_{j \le i}a_j$ 的和，就是查询 $1 \sim T$ 的区间历史和。

变成模板了，区间 chkmax 区间历史和，吉司机线段树直接做就行了。

大概讲一下怎么做。先用吉司机线段树把 chkmax 转化成对最小值的加法。

单点历史和这样做：用一次函数来表示。历史和为 $H$，当前时间为 $T$，当前数值为 $x$，有 $H = Tx + c$，我们要维护这个 $c$。当前对 $x$ 进行 $+k$ 的操作，设操作时刻为 $T_0$，发现 $H = T(x+k)-T_0 k + c$，那么将 $c - T_0 k$ 即可。

区间历史和就把所有点的 $x$ 和 $c$ 加在一起，是一样的。

::::success[code]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define int long long
#define fi first
#define se second
#define inf 2000000000
#define mod 998244353
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}

int n,q;
int ans[1000010];
struct cg{int x,t;};
vector<int> Q[1000010];
vector<cg> C[1000010];
int T=0;
struct beats{
	int mn[4000010],mn2[4000010],mns[4000010];
	int tagmn[4000010];
	int tagc[4000010],sum[4000010];
	int c[4000010];
	inline int ls(int x){return (x<<1);}
	inline int rs(int x){return (x<<1)|1;}
	inline void pushup(int x){
		if(mn[ls(x)]<mn[rs(x)]){
			mn[x]=mn[ls(x)];
			mns[x]=mns[ls(x)];
			mn2[x]=min(mn2[ls(x)],mn[rs(x)]);
		}
		else if(mn[ls(x)]>mn[rs(x)]){
			mn[x]=mn[rs(x)];
			mns[x]=mns[rs(x)];
			mn2[x]=min(mn[ls(x)],mn2[rs(x)]);
		}
		else {
			mn[x]=mn[ls(x)];
			mns[x]=mns[ls(x)]+mns[rs(x)];
			mn2[x]=min(mn2[ls(x)],mn2[rs(x)]);
		}
		sum[x]=sum[ls(x)]+sum[rs(x)];
		c[x]=c[ls(x)]+c[rs(x)];
	}
	inline void build(int x,int l,int r){
		if(l==r){
			mn[x]=0,mns[x]=1,mn2[x]=inf;
			sum[x]=0,c[x]=0;
			return ;
		}
		int mid=(l+r)>>1;
		build(ls(x),l,mid);build(rs(x),mid+1,r);
		pushup(x);
	}
	inline void pushdown(int x){
		if(tagc[x]){
			if(mn[ls(x)]<=mn[rs(x)]){
				tagc[ls(x)]+=tagc[x];
				c[ls(x)]+=mns[ls(x)]*tagc[x];
			}
			if(mn[ls(x)]>=mn[rs(x)]){
				tagc[rs(x)]+=tagc[x];
				c[rs(x)]+=mns[rs(x)]*tagc[x];
			}
			tagc[x]=0;
		}
		if(tagmn[x]){
			if(mn[ls(x)]<mn[rs(x)]){
				sum[ls(x)]+=(tagmn[x]-mn[ls(x)])*mns[ls(x)];
				mn[ls(x)]=tagmn[x];
				tagmn[ls(x)]=tagmn[x];
			}
			else if(mn[ls(x)]>mn[rs(x)]){
				sum[rs(x)]+=(tagmn[x]-mn[rs(x)])*mns[rs(x)];
				mn[rs(x)]=tagmn[x];
				tagmn[rs(x)]=tagmn[x];
			}
			else {
				sum[ls(x)]+=(tagmn[x]-mn[ls(x)])*mns[ls(x)];
				mn[ls(x)]=tagmn[x];
				sum[rs(x)]+=(tagmn[x]-mn[rs(x)])*mns[rs(x)];
				mn[rs(x)]=tagmn[x];
				tagmn[ls(x)]=tagmn[x];
				tagmn[rs(x)]=tagmn[x];
			}
			tagmn[x]=0;
		}
	}
	inline void chkmax(int x,int l,int r,int ql,int qr,int qx){
		if(mn[x]>=qx)return ;
		if(ql<=l&&r<=qr&&mn2[x]>qx){
			sum[x]+=(qx-mn[x])*mns[x];
			c[x]-=mns[x]*(qx-mn[x])*T;
			tagc[x]-=(qx-mn[x])*T;
			tagmn[x]=qx;
			mn[x]=qx;
			return ;
		}
		pushdown(x);
		int mid=(l+r)>>1;
		if(mid>=ql)chkmax(ls(x),l,mid,ql,qr,qx);
		if(mid<qr)chkmax(rs(x),mid+1,r,ql,qr,qx);
		pushup(x);
	}
	inline int qry(int x,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return sum[x]*T+c[x];
		pushdown(x);
		int ans=0,mid=(l+r)>>1;
		if(mid>=ql)ans+=qry(ls(x),l,mid,ql,qr);
		if(mid<qr)ans+=qry(rs(x),mid+1,r,ql,qr);
		return ans; 
	}
}stb;

signed main(){
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
	n=read(),q=read();
	for(int i=1;i<=n;i++)C[i].push_back((cg){0,1});
	for(int i=1;i<=q;i++){
		int x=read(),y=read();
		C[x].push_back((cg){y,i});
		Q[x].push_back(i);
	}
	stb.build(1,1,q);
	for(int i=1;i<=n;i++){
		int ln=C[i].size();
		for(int j=0;j<ln-1;j++){
			if(C[i][j+1].t==1)continue;
			else stb.chkmax(1,1,q,C[i][j].t,C[i][j+1].t-1,C[i][j].x);
		}
		stb.chkmax(1,1,q,C[i][ln-1].t,q,C[i][ln-1].x);
		T++;
		for(int j=0;j<Q[i].size();j++){
			int t=Q[i][j];
			ans[t]=stb.qry(1,1,q,1,t);
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	return 0;
}
```

::::
