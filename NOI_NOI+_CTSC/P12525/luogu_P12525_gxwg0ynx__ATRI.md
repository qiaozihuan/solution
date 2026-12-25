## 思路
取模显然对 $p$ 根号分治。设阈值为 $T$。$n$ 与 $q$ 同阶，接下来所有的 $q$ 都称为 $n$。

---
- $p > T$

这个很简单。

只有 $\frac{V}{p}$ 种数带来贡献。

考虑序列分块，设块长为 $B$。维护每一种数在块里出现次数的前缀和。每一次查询，整块通过前缀和 $O(\frac{V}{T})$ 得出贡献，散块暴力做。时间复杂度 $O(\frac{nV}{B}+nB+\frac{nV}{T})$，空间复杂度 $O(\frac{nV}{B})$。

---
- $p \le T $

这个也挺简单的。

只有 $T$ 种不同的 $p$。

我们可以对于每一个 $p$ 都处理出一个序列，具体的将原序列以 $\bmod$ $p$ 的值为第一关键字，值为第二关键字排序。需要桶排，时间复杂度 $O(nT)$，空间复杂度 $O(nT)$。

每一次询问容易找到 $\bmod$ $p=x$ 的位置，然后二分得到满足值属于 $[L,R]$ 的区间。那么我们只需要数这个区间内原序列位置属于 $[l,r]$ 的数的个数即可。

题目强制在线，没办法离线下来做。于是我们考虑序列分块加上序列分块。一个是排序后的序列，一个是原序列。两个序列长度肯定相同，设块长均为 $C$。

整块与整块预处理一个二维前缀和即可。时间复杂度应该是 $O(nT)$，空间复杂度 $O(VC^2)$。

对于散块，发现两个都好做，直接暴力做就行了。都在散块的会重复，判断一下。复杂度单次询问 $O(C)$。

这部分就做完了。时间复杂度 $O(nT+nC)$，空间复杂度 $O(nT+VC^2)$。

---
然后时间复杂度我不会算理论最优要取啥啊，反正总之就是 $O(\text{能过})$，直接全开 $\sqrt{n}$ 刚好 1.49s 通过此题。空间我也不会算啊，空间最大点 640.89MB。不过好写就是了。

## 代码
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
//#pragma GCC optimize(1,2,3,"Ofast","inline")
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
int T,B,V;
int n,q,ans;
int a[100010],s[200010];
struct node{int a,id;}av[100010];
inline bool cmpav(node x,node y){return x.a<y.a;}
int pnum[500][200010];
int L1[500][350],R1[500][350];
int vis[200010];
int ppnum[500][350][350];
vector<int> st[500];
vector<node> b[500];
int C1,C2;
int t1,t2;
int sum[500];
int bel[200010];
inline void ATRI1(){
	for(int i=1;i<=n;i++){
		s[a[i]]++;
		if(!(i%B)){
			int bel=i/B;
			for(int j=1;j<=V;j++)pnum[bel][j]=s[j];
		}
	}
	memset(s,0,sizeof s);
}

inline void ATRI2(){
	sort(av+1,av+n+1,cmpav);
	C1=sqrt(n);
	for(int i=1;i<=n;i++)bel[i]=(i-1)/C1+1;
	C2=sqrt(n);
	t2=(n-1)/C2+1;
	for(int p=1;p<T;p++){
		for(int i=1;i<=n;i++)st[av[i].a%p].push_back(i);
		int y=0;
		for(int i=0;i<p;i++){
			L1[p][i]=y;
			for(int j=0;j<st[i].size();j++){
				y++;
				b[p].push_back(av[st[i][j]]);
			}
			R1[p][i]=y-1;
		}
		y=0,t1=0;
		while(y<n){
			t1++;
			for(int i=1;i<=C1;i++){
				sum[bel[b[p][y].id]]++;
				y++;
				if(y==n)break;
			}
			for(int i=1;i<=t2;i++){
				ppnum[p][t1][i]=ppnum[p][t1][i-1]+sum[i];
			}
		}
		for(int i=1;i<=n;i++)st[av[i].a%p].clear();
	}
}

inline void ATRI(){
//	freopen("data.in","r",stdin);
//	freopen("data.out","w",stdout);
	n=read(),B=sqrt(V),T=sqrt(n);
	int ATRIQwQ=read();
	for(int i=1;i<=n;i++)a[i]=read(),V=max(V,a[i]),av[i].id=i,av[i].a=a[i];
	ATRI1();
	ATRI2();	
	q=read();
	while(q--){
		int l=read(),r=read(),L=read(),R=read(),p=read(),x=read();
		if(ATRIQwQ)l^=ans,r^=ans,L^=ans,R^=ans,p^=ans,x^=ans;
		ans=0;
		if(p>=T){
			int y=x;
			while(y<L)y+=p;
			while(y<=R)s[y]=1,y+=p;
			int LL=(l-1)/B+1,RR=(r-1)/B+1;
			if(LL==RR){
				for(int i=l;i<=r;i++)if(a[i]>=L&&a[i]<=R&&s[a[i]])ans++;
			}
			else {
				y=x;
				int rr=LL*B,ll=(RR-1)*B+1;
				while(y<L)y+=p;
				while(y<=R)ans+=pnum[RR-1][y]-pnum[LL][y],y+=p;
				for(int i=l;i<=rr;i++)if(a[i]>=L&&a[i]<=R&&s[a[i]])ans++;
				for(int i=ll;i<=r;i++)if(a[i]>=L&&a[i]<=R&&s[a[i]])ans++;
			}
			y=x;
			while(y<L)y+=p;
			while(y<=R)s[y]=0,y+=p;
			cout<<ans<<'\n';
		}
		else {
			int la=L1[p][x],ra=R1[p][x];
			int LL2=(l-1)/C2+1,RR2=(r-1)/C2+1;
			int ll=la,rr=ra,mid,lans=-1,rans=-1;
			while(ll<=rr){
				mid=(ll+rr)>>1;
				if(b[p][mid].a<=R)ll=mid+1,rans=mid;
				else rr=mid-1;
			}
			if(rans==-1){
				cout<<0<<'\n';
				continue;
			}
			ra=rans;
			ll=la,rr=ra;
			while(ll<=rr){
				mid=(ll+rr)>>1;
				if(b[p][mid].a>=L)rr=mid-1,lans=mid;
				else ll=mid+1;
			}
			if(lans==-1){
				cout<<0<<'\n';
				continue;
			}
			la=lans;
			int LL1=(la)/C1+1,RR1=(ra)/C1+1;
			if(LL1==RR1){
				for(int i=la;i<=ra;i++)
					if(l<=b[p][i].id&&b[p][i].id<=r)ans++;
				cout<<ans<<'\n';
			}
			else if(LL2==RR2){
				for(int i=l;i<=r;i++)
					if(a[i]%p==x&&L<=a[i]&&a[i]<=R)ans++;
				cout<<ans<<'\n';
			}
			else {
				ans+=ppnum[p][RR1-1][RR2-1]-ppnum[p][RR1-1][LL2]-ppnum[p][LL1][RR2-1]+ppnum[p][LL1][LL2];
				int Ra=(int)(la/C1+1)*C1-1,La=(int)(ra/C1)*C1;
				for(int i=la;i<=Ra;i++)
					if(l<=b[p][i].id&&b[p][i].id<=r)ans++,vis[b[p][i].id]=1;
				for(int i=La;i<=ra;i++)
					if(l<=b[p][i].id&&b[p][i].id<=r)ans++,vis[b[p][i].id]=1;
				int RRR=LL2*C2,LLL=(RR2-1)*C2+1;
				for(int i=l;i<=RRR;i++)
					if(a[i]%p==x&&L<=a[i]&&a[i]<=R&&!vis[i])ans++;
				for(int i=LLL;i<=r;i++)
					if(a[i]%p==x&&L<=a[i]&&a[i]<=R&&!vis[i])ans++;
				for(int i=la;i<=Ra;i++)
					if(l<=b[p][i].id&&b[p][i].id<=r)vis[b[p][i].id]=0;
				for(int i=La;i<=ra;i++)
					if(l<=b[p][i].id&&b[p][i].id<=r)vis[b[p][i].id]=0;
				cout<<ans<<'\n';
			}
		}
	}
	
}

int main(){
	ATRI();
	return 0;
}
```
