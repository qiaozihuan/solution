[。。。](https://www.luogu.com.cn/problem/AT_abc470_g)

怎么来了一集搬原题的，abc 搬搬得了洛谷公开赛也搬吗。

---

扫描线。

一个集合加入元素难以直接计算 mex，但是删去一个元素可以直接和原来的 mex 来 chkmin 得到新的 mex。

那么我们直接先预处理出所有 $r$ 到 $1$ 的 mex，然后从左往右扫描线，每次删去左端点的数，容易 chkmin 更新这个 mex 数组，再求区间异或和。

但是删除一个元素要考虑区间内还有没有相同的元素。所以每次 chkmin 只需要做到下一个相同元素的前一个就行。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define inf -2000000000
#define mod 998244353
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<3)+(x<<1)+(ch^48);
	return x*f;
}
int n,q;
int a[1000010],v[1000010],p[1000010];
struct STB{
	int mxa[4000010],se[4000010],tag1[4000010];
	int cnt[4000010];
	int ex[4000010];
	inline int ls(int x){return (x<<1);}
	inline int rs(int x){return (x<<1)|1;}
	inline void pushup(int x){
		int l=ls(x),r=rs(x);
		mxa[x]=max(mxa[l],mxa[r]);
		if(mxa[l]==mxa[r])se[x]=max(se[l],se[r]),cnt[x]=cnt[l]+cnt[r];
		if(mxa[l]<mxa[r])se[x]=max(se[r],mxa[l]),cnt[x]=cnt[r];
		if(mxa[l]>mxa[r])se[x]=max(se[l],mxa[r]),cnt[x]=cnt[l];
		ex[x]=ex[ls(x)]^ex[rs(x)];
	}
	inline void build(int x,int l,int r){
		if(l==r){
			mxa[x]=p[l];
			se[x]=inf,cnt[x]=1;
			ex[x]=mxa[x];
			return ;
		}
		int mid=(l+r)>>1;
		build(ls(x),l,mid);build(rs(x),mid+1,r);
		pushup(x);
	}
	inline void change(int x,int k1,int l,int r){
		if(cnt[x]&1)ex[x]^=mxa[x];
		mxa[x]+=k1;
		tag1[x]+=k1;
		if(cnt[x]&1)ex[x]^=mxa[x];
	}
	inline void pushdown(int x,int l,int r){
		int mid=(l+r)>>1;
		int mx=max(mxa[ls(x)],mxa[rs(x)]);
		if(mx==mxa[ls(x)])change(ls(x),tag1[x],l,mid);
		if(mx==mxa[rs(x)])change(rs(x),tag1[x],mid+1,r);
		tag1[x]=0;
	}
	inline int qsum(int x,int l,int r,int ql,int qr){
		if(ql>r||qr<l)return 0;
		if(ql<=l&&r<=qr)return ex[x];
		pushdown(x,l,r);
		int mid=(l+r)>>1;
		return qsum(ls(x),l,mid,ql,qr)^qsum(rs(x),mid+1,r,ql,qr);
	}
	inline void chkn(int x,int l,int r,int ql,int qr,int k){
		if(ql>r||qr<l||k>=mxa[x])return ;
		if(ql<=l&&r<=qr&&se[x]<k){
			if(cnt[x]&1)ex[x]^=mxa[x];
			tag1[x]-=mxa[x]-k;
			mxa[x]=k;
			if(cnt[x]&1)ex[x]^=mxa[x];
			return ;
		}
		pushdown(x,l,r);
		int mid=(l+r)>>1;
		chkn(ls(x),l,mid,ql,qr,k);chkn(rs(x),mid+1,r,ql,qr,k);
		pushup(x);
	}
}T;

int ans=0,las[1000010];

signed main(){
	n=read();
	for(int i=1;i<=n;i++)a[i]=read();
	int as=0;
	for(int i=1;i<=n;i++){
		v[a[i]]=1;
		while(v[as])as++;
		p[i]=as;
	}
	for(int i=0;i<=n;i++)v[i]=n+1;
	for(int i=n;i>=1;i--)las[i]=v[a[i]],v[a[i]]=i;
	T.build(1,1,n);
	for(int i=1;i<=n;i++){
		ans^=T.qsum(1,1,n,i,n);
		T.chkn(1,1,n,i,las[i]-1,a[i]);
	}
	cout<<ans<<'\n';
	return 0;
}



```

::::
