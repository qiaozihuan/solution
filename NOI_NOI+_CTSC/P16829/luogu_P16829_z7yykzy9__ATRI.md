::::info[鲜花]
中考前最后一篇题解。

卡空间不会卡啊很困难啊，最后给 AI 卡空间跟我说指数很小可以用 ```unsigned char```，我的问题。

键盘逗号句号有点坏了咋老断触，所以制作不易不要踩我。
::::
省流：bitset 乱草。  
所以是一个在线的做法。

## 做法

值域挺小。

考虑把区间 lcm 转变成所有因数的，区间内所有数的这个因数的指数取 max，的次方，乘起来。~~我是断句大神。~~

先对质因数根号分治，大于根号的为大质数，小于等于根号为小质数。容易发现一个数的大质数只可能有一个，而小质数只有 $65$ 个。

考虑到 test_69，我们对于小质数直接用这个啥势能线段树啊，一模一样就不讲了。直接维护每个小因数的次数的最值。容易的。

大质数我们发现只需要在乎是否出现不用考虑几次，因为次数肯定只有 $0$ 和 $1$。

直接每个结点的维护一个 bitset 来存出现过什么质数，需要开 $400000 \times 10000$ 的 bitset。

修改直接暴力做，除非当前节点没有大质数或只有不用修改的大质数就返回。这样往下找肯定会修改至少一个数，每个数只会被改一次，复杂度应该是对的。

查询返回一个 bitset，我们直接一个一个判断大质数是否需要乘。其实我也不知道为啥能过（雾。

我们发现 bitset 已经 470MB 了，那咋办。  
发现质因数次数很小，小质数的线段树上的 $mx$ 数组直接上 ```unsigned char```，这使我想起了天降之物。

于是过了。复杂度 $O(\text{能过})$，bitset 好快啊。

过几天别给我 hack 了。

::::success[code]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
// #pragma GCC optimize(1,2,3,"Ofast","inline")
#define int long long
#define mod 998244353
using namespace std;
inline int read(){
	int x=0;char ch=getchar();
	int f=1;
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
const int inf=1e18;
int ans[200010];
int n,q;
int aa[200010],a[400010];
int pri[10000];
int z[200010];
int pp[100010];

struct QC{int opt,l,r,x;}cz[200010];
inline void pri_init(){
	pri[1]=2;
	int ctt=1;
	for(int i=3;i<=100000;i++){
		int f=1;
		for(int j=2;j<=sqrt(i);j++)if(!(i%j))f=0;
		if(f)pri[++ctt]=i;
	}
}
inline int lcm(int x,int y){
	if((x*1.0/inf)>(__gcd(x,y)*1.0/y))return inf;
	return x*1.0/__gcd(x,y)*y;
}
struct SGT{
	int s[400010];
	unsigned char mx[400010][100];
	inline int ls(int x){return (x<<1);}
	inline int rs(int x){return (x<<1)|1;}
	inline void pushup(int x){
		s[x]=lcm(s[ls(x)],s[rs(x)]);
		for(int i=1;i<=65;i++)mx[x][i]=max(mx[ls(x)][i],mx[rs(x)][i]);
	}
	inline void build(int x,int l,int r){
		if(l==r){
			s[x]=a[l];
			int cnt=s[x];
			for(int i=1;i<=65;i++){
				mx[x][i]=0;
				while(!(cnt%pri[i]))mx[x][i]++,cnt/=pri[i];
			}
			return ;
		}
		int mid=(l+r)>>1;
		build(ls(x),l,mid);build(rs(x),mid+1,r);
		pushup(x);
	}
	inline void upd(int x,int l,int r,int ql,int qr,int qx){
		if(r<ql||l>qr)return ;
		if(l==r){
			s[x]=__gcd(s[x],qx);
			int cnt=s[x];
			for(int i=1;i<=65;i++){
				mx[x][i]=0;
				while(!(cnt%pri[i]))mx[x][i]++,cnt/=pri[i];
			}
			return ;
		}
		if(ql<=l&&r<=qr&&(__gcd(qx,s[x])==s[x]))return ;
		int mid=(l+r)>>1;
		upd(ls(x),l,mid,ql,qr,qx);upd(rs(x),mid+1,r,ql,qr,qx);
		pushup(x);
	}
	inline int mxx(int x,int l,int r,int ql,int qr,int qx){
		if(ql<=l&&r<=qr)return mx[x][qx];
		int mid=(l+r)>>1;
		int as=0;
		if(mid>=ql)as=mxx(ls(x),l,mid,ql,qr,qx);
		if(mid<qr)as=max(as,mxx(rs(x),mid+1,r,ql,qr,qx));
		return as;
	}
}sgt;


struct SGT2{
	 bitset<9600> c[400010];
	 inline int ls(int x){return (x<<1);}
	 inline int rs(int x){return (x<<1)|1;}
	 inline void pushup(int x){
	 	c[x]=c[ls(x)]|c[rs(x)];
	 }
	 inline void build(int x,int l,int r){
	 	if(l==r){
	 		c[x].set(pp[aa[l]]);
	 		return ;
		}
		int mid=(l+r)>>1;
		build(ls(x),l,mid);build(rs(x),mid+1,r);
		pushup(x);
	 }
	 inline void upd(int x,int l,int r,int ql,int qr,int qx){
		if(l==r){
	 		c[x].reset(pp[aa[l]]);
			return ;
		}
		int mid=(l+r)>>1;
		if(!(c[ls(x)].count()==0||(c[ls(x)].count()==1&&c[ls(x)][qx]))&&mid>=ql)upd(ls(x),l,mid,ql,qr,qx);
		if(!(c[rs(x)].count()==0||(c[rs(x)].count()==1&&c[rs(x)][qx]))&&mid<qr)upd(rs(x),mid+1,r,ql,qr,qx);
		pushup(x);
	}
	inline bitset<9600> qry(int x,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr)return c[x];
		int mid=(l+r)>>1;
		bitset<9600> ans=1;
		if(mid>=ql)ans=ans|qry(ls(x),l,mid,ql,qr);
		if(mid<qr)ans=ans|qry(rs(x),mid+1,r,ql,qr);
		return ans;
	}
}sgt2;


vector<int> G[200010];
int cnt=0;
int dfn[200010];
int ll[200010],rr[200010];
inline void dfs(int x,int fa){
	dfn[x]=++cnt;
	ll[x]=cnt;
	a[cnt]=aa[x];
	for(int i=0;i<G[x].size();i++){
		if(G[x][i]==fa)continue;
		dfs(G[x][i],x);
	}
	rr[x]=cnt;
}
int p[200010];
signed main(){
	pri_init();
	n=read(),q=read();
	for(int i=1;i<=n;i++)aa[i]=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		G[u].push_back(v),G[v].push_back(u);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)aa[i]=a[i];
	for(int i=1;i<=n;i++){
		for(int j=1;j<=65;j++){
			while(!(aa[i]%pri[j]))aa[i]/=pri[j];
		}
		if(aa[i]!=1)pp[aa[i]]=1;
	}
	int ww=0;
	for(int i=1;i<=100000;i++){
		if(pp[i])pp[i]=++ww,p[ww]=i;
	}
	sgt.build(1,1,n);
	sgt2.build(1,1,n);
	for(int i=1;i<=q;i++){
		int opt=read(),x=read(),y;
		int l=ll[x],r=rr[x];
		if(opt==1)y=read();
		if(opt==1)cz[i]=(QC){1,l,r,y};
		else cz[i]=(QC){2,l,r,0};
	}
	for(int i=1;i<=q;i++){
		int opt=cz[i].opt,l=cz[i].l,r=cz[i].r,x=cz[i].x;
		if(opt==1){
			sgt.upd(1,1,n,l,r,x);
			for(int j=1;j<=65;j++){
				while(!(x%pri[j]))x/=pri[j];
			}
			sgt2.upd(1,1,n,l,r,pp[x]);
		}
		else {
			int ans=1;
			for(int j=1;j<=65;j++){
				int yy=sgt.mxx(1,1,n,l,r,j);
				if(!yy)continue;
				while(yy--)ans=ans*pri[j]%mod;
			}
			bitset<9600> cc=sgt2.qry(1,1,n,l,r);
			for(int i=1;i<=ww;i++)if(cc[i])ans=ans*p[i]%mod;
			cout<<ans<<'\n';
		}
	}
	
	return 0;
}
```
::::
