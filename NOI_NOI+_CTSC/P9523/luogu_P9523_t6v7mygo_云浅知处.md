显然任意时刻 $X,Y$ 肯定是最终串的一个区间，因此我们考虑区间 DP。

设 $f(l,r)$ 表示合成 $[l,r]$ 所需的最小代价，分最后一次有效操作是粘贴还是加字符讨论。

如果是加字符，有 $f(l,r)\leftarrow f(l,r-1)+A$。

如果是粘贴，那么如果粘贴了一个 $[k+1,r]$，考虑到剪切的时候会直接变成空串，于是我们一定是先用最小代价构造出 $s[k+1,r]$，然后需要算出，如果剪贴板里面是 $s[k+1,r]$，那么构造出 $s[l,r]$ 最少需要多少代价。

如果粘贴一次还不如直接加字符，即 $A\times (r-k)<C$，那显然没有用。

否则我们应该粘贴尽可能多次，也就是说要在 $[l,r]$ 中找到尽可能多的不交子串 $s[k+1,r]$。

考虑先枚举 $r$，然后枚举 $k$，对所有的 $l$ 做贡献。枚举完 $r,k$ 之后，设 $c_i$（$i\le r$）为 $[i,r]$ 中子串 $[k+1,r]$ 的最多不交出现次数，我们相当于要做转移
$$
f(k+1,r)+B+(r-l+1-c_l\times (r-k))\times A+c_l\times C\to f(l,r)
$$
注意到 $c_i\le \frac{r}{r-k}$，考虑对一段相同的 $c_l$ 一起做贡献，那么是一个区间对公差为 $A$ 的等差数列 chkmin 的形式，可以简单维护。这样对一个 $r$，只需要 $O(r\log r)$ 次区间 chkmin。进一步发现区间可以放宽成前缀，于是可以 $O(1)$ 进行一次操作。

现在还需要求一个 $p$ 前面 $[l,r]$ 最后一次出现的位置，注意我们会对一个 $[l,r]$ 询问若干递减的 $p$，在 SAM 上定位到 $[l,r]$ 这个节点，然后在 endpos 集合里维护一个指针即可做到均摊 $O(1)$。

综上，总复杂度 $O(N^2\log N)$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

const int mod=998244353;
int ksm(int x,ll y,int p=mod){
	int ans=1;y%=(p-1);
	for(int i=y;i;i>>=1,x=1ll*x*x%p)if(i&1)ans=1ll*ans*x%p;
	return ans%p;
}
int inv(int x,int p=mod){return ksm(x,p-2,p)%p;}
mt19937 rnd(time(0));
int randint(int l,int r){return rnd()%(r-l+1)+l;}
void add(int &x,int v){x+=v;if(x>=mod)x-=mod;}
void Mod(int &x){if(x>=mod)x-=mod;}
int cmod(int x){if(x>=mod)x-=mod;return x;}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=2505;
const int D=26;
int n,s[N],id[N][N];

const int M=N*2;
int nxt[M][D],len[M],fa[M],lst=1,tot=1;
vector<int>endp[M],G[M];

void ins(int i,int c){
	int np=++tot,p=lst;len[np]=len[p]+1,lst=np,endp[np].emplace_back(i);
	while(p&&nxt[p][c]==0)nxt[p][c]=np,p=fa[p];
	if(p==0)return fa[np]=1,void();
	int q=nxt[p][c];
	if(len[q]==len[p]+1)return fa[np]=q,void();
	int nq=++tot;fa[nq]=fa[q],fa[q]=fa[np]=nq;
	memcpy(nxt[nq],nxt[q],sizeof(nxt[nq]));
	while(p&&nxt[p][c]==q)nxt[p][c]=nq,p=fa[p];
}

void buildtree(){
	for(int i=1;i<=tot;i++)if(fa[i])G[fa[i]].emplace_back(i);
}
void dfs(int u){
	for(int v:G[u]){
		dfs(v);
		for(int j:endp[v])endp[u].emplace_back(j);
	}
	sort(endp[u].begin(),endp[u].end());
}

ll f[N],A,B,C,g[N];

signed main(void){

#ifndef ONLINE_JUDGE
	freopen("in.in","r",stdin);
#endif

	n=read();
	for(int i=1;i<=n;i++){
		char c=getchar();while(!(c>='a'&&c<='z'))c=getchar();
		s[i]=c-'a',ins(i,s[i]);
	}
	A=read(),B=read(),C=read();
	
	buildtree(),dfs(1);
	for(int i=1;i<=n;i++)id[i][i-1]=1;
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++)id[i][j]=nxt[id[i][j-1]][s[j]];
	}
	
	auto work=[&](int l,int r,ll v){
		int u=id[l][r];vector<int>&vec=endp[u];
		int it=vec.size()-1;
		auto mdf=[&](int lim){while(it>=0&&vec[it]>lim)it--;};
		mdf(r);int k=r-l+1,cnt=1;
		while(it!=-1){
			int p=vec[it]-k+1;
			cmin(g[p],1ll*(r+1-cnt*k)*A+1ll*cnt*C+B+v);
			cnt++,mdf(p-1);
		}
	};
	
	for(int i=1;i<=n;i++){
		memset(g,63,sizeof(g));
		for(int j=i;j>=1;j--)f[j]+=A;
		for(int j=i;j>=1;j--){
			cmin(g[j],g[j+1]),cmin(f[j],g[j]-A*j);
			work(j,i,f[j]);
		}
	}
	
	cout<<f[1]<<endl;

	return 0;
}
```
