注意到 $k=n\times 30$，容易想到这是压缩 $n$ 个数字传递信息。

不妨猜测要构造一个多项式来表示 $map$ 的映射，由于最多有 $n$ 个数字，因此最高项为 $n-1$ 次项。

注意到 $x,y\le 10^9$，不妨令该函数对 $10^9+7$ 取模。

拉格朗日插值我们是不会的，注意到 $n\le 100$，不妨使用高斯消元即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define maxn 105
using namespace std;
namespace CZS_Office{
	inline int read(){
		int x=0,f=1;
		char ch=getchar();
		while(ch<'0'||ch>'9'){
			if(ch=='-')f=-1;
			ch=getchar();
		}
		while('0'<=ch&&ch<='9')x=x*10+ch-'0',ch=getchar();
		return x*f;
	}
	inline void write(int x){
		if(x<0){putchar('-');x=-x;}
		if(x>9)write(x/10);putchar(x%10+'0');
		return;
	}
	inline void openfile(){
		freopen(".in","r",stdin);
		freopen(".out","w",stdout);
		return;
	}
	inline void IOS(){
		ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
		return;
	}
	mt19937 rnd(time(0));
	inline void FC(){
		system("fc  .out  .ans");
		return;
	}
}
using namespace CZS_Office;
int T,mat[maxn][maxn],n,x[maxn],y[maxn];
const int mod=1e9+7;int k;
inline int ksm(int d,int z){
	int res=1;
	while(z){
		if(z&1)res=(res*d)%mod;
		d=(d*d)%mod;z>>=1; 
	}
	return res;
}
inline void goushi(){
	for(int x=1;x<=n;++x){
		if(mat[x][x]==0){
			for(int j=x+1;j<=n;++j){
				if(mat[j][x]!=0){
					for(int k=1;k<=n+1;++k)swap(mat[x][k],mat[j][k]);
					break;
				}
			}
		}
		int base=mat[x][x];
		for(int j=1;j<=n+1;++j)mat[x][j]=mat[x][j]*ksm(base,mod-2)%mod;
		for(int j=1;j<=n;++j){
			if(j==x)continue;
			int res=mat[j][x];
			for(int k=1;k<=n+1;++k)mat[j][k]-=res*mat[x][k],mat[j][k]=(mat[j][k]%mod+mod)%mod;
		}
	}
	for(int i=1;i<=n;++i)
		for(int j=1;j<=n;++j)
			if(mat[j][i]==1)
				swap(mat[j],mat[i]);
	return;
}
inline void GOGO_SET_PASSWORD(){
	n=read();for(int i=1;i<=n;++i)x[i]=read(),y[i]=read();
	for(int i=1;i<=n;++i){
		for(int j=0;j<n;++j)
			mat[i][j+1]=ksm(x[i],j);
		mat[i][n+1]=y[i]%mod;
	}
	goushi();
	cout<<n*30<<"\n";
	for(int i=0;i<n;++i){
		cerr<<mat[i+1][n+1]<<" ";
		for(int j=0;j<30;++j){
			if(mat[i+1][n+1]&(1ll<<j))cout<<"1";
			else cout<<"0";
		}
	}
	return;
}
int xiang[maxn],q;
inline void GOGO_ANSWER_CZS_QUERY(){
	n=read();q=read();k=read();
	for(int i=0;i<n;++i){
		for(int j=0;j<30;++j){
			char czs;cin>>czs;
			if(czs=='1')xiang[i]+=(1ll<<j);
		}
	}
	while(q--){
		int x=read(),y=0;
		for(int i=0;i<n;++i)y=(y+ksm(x,i)*xiang[i]%mod)%mod;
		write(y);putchar('\n');
	}
	return;
}
signed main(){
	T=read();
	if(T==1)GOGO_SET_PASSWORD();
	else GOGO_ANSWER_CZS_QUERY();
	return 0;
}
```
