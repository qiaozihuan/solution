这题很像歌唱王国阿。

于是先转计数，统计 $a_i$ 为 $i$ 位置作为第一个出现的名字的结束的方案数。如此可保证不重不漏。因此我们希望求出 $F=\sum a_ix^i$。

类似地，设 $G=\sum b_ix^i$，$b_i$ 为 $i$ 位置结束还未出现名字的方案数。

我们可以得出两个关系。

$$1+mxG=F+G$$

意义为还没出现添加一个字符后名字可能会第一次出现，也可能不出现。

$$x^{|S|}G=F\sum _{s[1:i]=s[|s|-i+1:|s|]}x^{|s|-i}$$

意义为没出现的强行加上一个名字序列可能会在任意 border 位置结束（当然也可能在最后才结束）。

综上，设

$$H(x)=\sum _{s[1:i]=s[|s|-i+1:|s|]}x^{|s|-i}$$

有

$$F=\frac{x^{|s|}}{(H-mxH+x^{|s|})}$$

KMP 求出 $H$ 后求逆即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=6e5+5,mod=998244353,G=3;
int lim,L,r[maxn],iG;
int qp(int a,int b){
	if(b==0)return 1;
	int T=qp(a,b>>1);T=T*T%mod;
	if(b&1)return T*a%mod;
	return T;
}
void ntt(int a[],int tp){
	for(int i=0;i<lim;i++)if(r[i]>i)swap(a[i],a[r[i]]);
	for(int mid=1;mid<lim;mid<<=1){
		int wn=qp(tp==1?G:iG,(mod-1)/(mid<<1));
		for(int j=0;j<lim;j+=(mid<<1)){
			int W=1;
			for(int k=0;k<mid;k++,W=W*wn%mod){
				int x=a[j+k],y=a[j+k+mid]*W%mod;
				a[j+k]=(x+y)%mod,a[j+k+mid]=(x-y+mod)%mod;
			}
		}
	}
	int I=qp(lim,mod-2);
	if(tp==-1)for(int i=0;i<lim;i++)a[i]=a[i]*I%mod;
}
void qsy(int x){
	lim=1,L=0;
	while(lim<(x<<1))lim<<=1,L++;
	for(int i=1;i<lim;i++)r[i]=(r[i>>1]>>1)|((i&1)<<L-1);
}
int c[maxn];
void Inv(int a[],int b[],int len){
	if(len==1){
		b[0]=qp(a[0],mod-2);
		return ;
	}
	Inv(a,b,(len+1)>>1);
	qsy(len);
	memset(c,0,sizeof(c));
	for(int i=0;i<len;i++)c[i]=a[i];
	ntt(c,1);ntt(b,1);
	for(int i=0;i<lim;i++)b[i]=(2-b[i]*c[i]%mod+mod)%mod*b[i]%mod;
	ntt(b,-1);
	for(int i=len;i<lim;i++)b[i]=0;
}
int n,m,k,P[maxn],C[maxn],T[maxn],A[maxn],s[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	iG=qp(G,mod-2);
	cin>>n>>m>>k;
	for(int i=1;i<=k;i++)cin>>s[i];
	P[1]=0;int j=0;
	for(int i=2;i<=k;i++){
		while(j&&s[j+1]!=s[i])j=P[j];
		if(s[j+1]==s[i])++j;
		P[i]=j;
	}
	int now=k;
	while(now){
		C[k-now]=1;
		now=P[now];
	}
	T[0]=C[0];
	for(int i=1;i<=k;i++)T[i]=(C[i]-m*C[i-1]%mod+mod)%mod;
	(T[k]+=1)%=mod;
	Inv(T,A,n);int ans=0;
	for(int i=0;i<=n-k;i++)(ans+=qp(m,n-(k+i))*A[i]%mod)%=mod;
	ans=ans*qp(qp(m,n),mod-2)%mod;
	cout<<ans<<endl;
	return 0;
}
```
