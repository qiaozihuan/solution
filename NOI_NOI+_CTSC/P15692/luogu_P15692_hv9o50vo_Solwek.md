题目可以转化成求 $[x^0]\prod(2x^{a_i}+x^0)$，其中乘法是异或卷积（我们定义 $x^a\times x^b=x^{a\ \text{xor}\ b}$）。

首先序列比较不好看，设 $x$ 出现了 $cnt_x$ 次，那么式子变成 $[x^0]\prod(2x^{i}+x^0)^{cnt_i}$，而对于每个 $i$ 这个东西的 $cnt_i$ 次幂结果是可以直接算的，于是我们就可以转化成对于每个值 $i$ 有一个多项式。

但是直接暴力将 $V$ 个式子卷起来复杂度太高了，无法接受。但是我们可以发现单个式子里有值的位置比较少，考虑按照值域分治卷积。

每次钦定一个二进制位是 $0$ 或者 $1$，这样我们需要卷的两个数组对应的二进制前缀是一样的，把钦定的二进制前缀看成一个整体，那么前缀对应的情况只有取或不取，那么我们卷积的复杂度就只跟剩余的部分有关，直接卷起来即可，那么复杂度就是 $O(V\log^2V)$。

代码中采用了递归进行这一过程。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=1<<17,mod=998244353;
int n;
int cnt[N];
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int f[N],g[N],pw2[N];
int C(int n,int m){return f[n]*g[m]%mod*g[n-m]%mod;}
void fwt(vector<int>&x,int op){
	int l=(int)log2(x.size()+1);
	for(int len=1;len<(1<<l);len=len<<1){
		for(int i=0;i<(1<<l);i+=(len<<1)){
			for(int j=0;j<len;j++){
				int A=x[i+j],B=x[i+j+len];
				x[i+j]=(A+B)*op%mod;
				x[i+j+len]=(A-B)*op%mod;
			}
		}
	}
}
struct poly{
	vector<int>p;
	void init(int n){for(int i=0;i<n;i++)p.push_back(0);}
	void operator =(poly q){
		int n=p.size();
		for(int i=0;i<n;i++)p[i]=q.p[i];
	} 
	poly operator +(poly q){
		int n=p.size();
		vector<int>tmp;
		for(int i=0;i<n;i++)tmp.push_back(p[i]+q.p[i]);
		return {tmp};
	} 
	poly operator *(poly q){
		int n=p.size();
		vector<int>a,b;
		for(int i=0;i<n;i++)a.push_back(p[i]),b.push_back(q.p[i]);
		fwt(a,1);fwt(b,1);for(int i=0;i<n;i++)a[i]=a[i]*b[i]%mod;
		fwt(a,499122177);
		return {a};
	} 
};
struct pii{poly x[2];};
pii qwq(pii a,pii b){
	int len=a.x[0].p.size();
	a.x[0].init(len);a.x[1].init(len);
	b.x[0].init(len);b.x[1].init(len);
	for(int i=0;i<len;i++)b.x[1].p[i+len]=b.x[1].p[i],b.x[1].p[i]=0;
	pii res;res.x[0].init(len<<1);res.x[1].init(len<<1);
	res.x[0]=a.x[0]*b.x[0]+a.x[1]*b.x[1];
	res.x[1]=a.x[0]*b.x[1]+a.x[1]*b.x[0];
	return res;
}
void add(int &x,int y){
	x+=y;
	x=(x>=mod?x-mod:x);
}
pii solve(int l,int r){
	if(r-l<=1){
		pii res;res.x[0].init(1);res.x[1].init(1);
		for(int i=0;i<=cnt[l];i++){
			if(i&1)add(res.x[1].p[0],C(cnt[l],i)*pw2[i]%mod);
			else add(res.x[0].p[0],C(cnt[l],i)*pw2[i]%mod);
		}
		return res;
	}
	int mid=(l+r)>>1;
	return qwq(solve(l,mid),solve(mid,r));
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    f[0]=1;pw2[0]=1;
    for(int i=1;i<N;i++)f[i]=f[i-1]*i%mod,pw2[i]=pw2[i-1]*2%mod;
    g[N-1]=qpow(f[N-1],mod-2);
    for(int i=N-1;i>=1;i--)g[i-1]=g[i]*i%mod;
   	cin>>n;
   	for(int i=1;i<=n;i++){
   		int x;
   		cin>>x;
   		cnt[x]++;
	}
	pii ans=solve(0,1<<17);
	cout<<(ans.x[0].p[0]+ans.x[1].p[0]+2*mod)%mod<<'\n';
    return 0;
}
```
