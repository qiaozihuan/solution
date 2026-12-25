快退役了，写点题解。

来个叉姐教的 $O(n^4)$ 做法。

首先一开始的 $O(n^5)$ 做法和其他题解差不多，首先我们设 $f_{l,r,k}$ 表示 $[l,r]$ 用 $k$ 次删掉，且位置 $l$ 是最后一次删的。那么我们每次就是找出最后一次删除的子序列转移，这部分 dp 可以参考代码。
```cpp
//O(n^5)
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int sum=0,fh=1;
	char c=getchar();
	while(c>'9'||c<'0'){
		if(c=='-')fh=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		sum*=10;
		sum+=c-'0';
		c=getchar();
	}
	return sum*fh;
}
#define maxn 55
int n,a[maxn];
const int mod=1e9+7;
void add(int &x,int y){
	x+=y;if(x>=mod)x-=mod;return ;
}
int fp(int x,int y){
	int sum=1;
	while(y){
		if(y&1)sum=1ll*sum*x%mod;
		y>>=1;x=1ll*x*x%mod;
	}
	return sum;
}
int fac[maxn],inv[maxn];
void build(){
	fac[0]=1;for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[n]=fp(fac[n],mod-2);for(int i=n;i;i--)inv[i-1]=1ll*inv[i]*i%mod;
	return ;
}
int calc(int x,int y){
	if(x<y||y<0)return 0;
	return 1ll*fac[x]*inv[x-y]%mod*inv[y]%mod;
}
int f[maxn][maxn][maxn],g[maxn][maxn][maxn];
int main(){
//    freopen(".in","r",stdin);
//    freopen(".out","w",stdout);
	n=read();build();
	for(int i=1;i<=n;i++){
		a[i]=read();f[i][i-1][0]=1;
	}
	f[n+1][n][0]=1;
	for(int l=n;l;l--)for(int r=l;r<=n;r++){
		int len=r-l+1;
		for(int i=0;i<len;i++)add(g[l][r][i],f[l+1][r][i]);
		for(int i=l+1;i<=r;i++)if(a[i]==a[l])for(int j=0;j<i-l;j++)for(int k=0;k<=r-i;k++){
			add(g[l][r][j+k],1ll*f[l+1][i-1][j]*g[i][r][k]%mod*calc(j+k,k)%mod);
		}
		for(int i=l;i<=r;i++)for(int j=0;j<=i-l;j++)for(int k=0;k<=r-i;k++){
			add(f[l][r][j+k+1],1ll*f[l][i-1][j]*g[i][r][k]%mod*calc(j+k,k)%mod);
		} 
		//for(int i=0;i<=len;i++)cout<<i<<" "<<f[l][r][i]<<endl;
	}
	int ans=0;
	for(int i=0;i<=n;i++)add(ans,f[1][n][i]);
	printf("%d\n",ans);
//	  fclose(stdin);
//    fclose(stdout);
	return 0;
}

```
然后接下来我们优化一下，我们发现每个 $f_{l,r}$ 实际上是个 egf，然后我们 dp 过程就是把 egf 卷起来然后右移。然后我们维护点值，这样卷积就是 $O(n)$ 的，然后我们右移其实就是积分，我们全部加起来之后积一次就行，只有 $O(n^2)$ 个区间，每次积分 $O(n^2)$，这里也是 $O(n^4)$ 的，然后最后插值是 $O(n^2)$，总复杂度 $O(n^4)$。
代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int sum=0,fh=1;
	char c=getchar();
	while(c>'9'||c<'0'){
		if(c=='-')fh=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		sum*=10;
		sum+=c-'0';
		c=getchar();
	}
	return sum*fh;
}
#define maxn 55
int n,a[maxn];
const int mod=1e9+7;
void add(int &x,int y){
	x+=y;if(x>=mod)x-=mod;return ;
}
int fp(int x,int y){
	int sum=1;
	while(y){
		if(y&1)sum=1ll*sum*x%mod;
		y>>=1;x=1ll*x*x%mod;
	}
	return sum;
}
int fac[maxn],inv[maxn];
void build(){
	fac[0]=1;for(int i=1;i<=n;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[n]=fp(fac[n],mod-2);for(int i=n;i;i--)inv[i-1]=1ll*inv[i]*i%mod;
	return ;
}
int calc(int x,int y){
	if(x<y||y<0)return 0;
	return 1ll*fac[x]*inv[x-y]%mod*inv[y]%mod;
}
struct node{
	int d[maxn];
	node(){
		memset(d,0,sizeof(d));
	}
}f[maxn][maxn],g[maxn][maxn];
node nplus(node &a,node &b){
	node c;
	for(int i=0;i<=n;i++)add(c.d[i],a.d[i]),add(c.d[i],b.d[i]);
	return c;
}
node mul(node &a,node &b){
	node c;
	for(int i=0;i<=n;i++)c.d[i]=1ll*a.d[i]*b.d[i]%mod;
	return c;
}
node dtof(vector<int > &a){
	node b;
	for(int i=0;i<=n;i++)for(int j=a.size()-1;j>=0;j--){
		b.d[i]=1ll*b.d[i]*i%mod;
		add(b.d[i],a[j]);
	}
	return b;
}
vector<int > vmul(vector<int > &a,vector<int > &b){
	vector<int > c(a.size()+b.size()-1);
	for(int i=0;i<a.size();i++)for(int j=0;j<b.size();j++)add(c[i+j],1ll*a[i]*b[j]%mod);
	return c;
}
vector<int > vdiv(vector<int > a,vector<int > &b){//b.size()=2
	vector<int > c(a.size()-1);
	for(int i=a.size()-1;i;i--){
		c[i-1]=a[i];add(a[i-1],(mod-1ll*c[i-1]*b[0]%mod)%mod);
	}
	return c;
}
vector<int > ftod(node &a){
	vector<int > b(n+1);
	vector<int > stmul={1};
	for(int j=0;j<=n;j++){
		vector<int > qwq={mod-j,1};
		stmul=vmul(stmul,qwq);
	}
	for(int i=0;i<=n;i++){
		vector<int > nmul={mod-i,1};
		vector<int > dmul={a.d[i]};
		nmul=vdiv(stmul,nmul);
		for(int j=0;j<=n;j++)if(i!=j){
			dmul[0]=1ll*dmul[0]*fp(i-j+(i<j?mod:0),mod-2)%mod;
		}
		nmul=vmul(nmul,dmul);
		for(int j=0;j<min(n+1,(int)nmul.size());j++)add(b[j],nmul[j]);
	}
	return b;
}
node shift(node &a){
	vector<int > b=ftod(a);
	for(int i=n;i;i--){
		b[i]=1ll*b[i-1]*inv[i]%mod*fac[i-1]%mod;
	}
	b[0]=0;
	return dtof(b);
}
int main(){
//    freopen(".in","r",stdin);
//    freopen(".out","w",stdout);
	n=read();build();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	for(int i=1;i<=n+1;i++)for(int j=0;j<=n;j++)f[i][i-1].d[j]=1;
	for(int l=n;l;l--)for(int r=l;r<=n;r++){
		g[l][r]=f[l+1][r];
		for(int i=l+1;i<=r;i++)if(a[i]==a[l]){
			node qwq=mul(f[l+1][i-1],g[i][r]);
			g[l][r]=nplus(g[l][r],qwq);
		}
		for(int i=l;i<=r;i++){
			node qvq=mul(f[l][i-1],g[i][r]);
			f[l][r]=nplus(f[l][r],qvq);
			//vector<int > qwq=ftod(qvq);
			//for(int j=0;j<n;j++)add(qaq[j+1],1ll*qwq[j]*inv[j+1]%mod*fac[j]%mod);
		}
		vector<int > qaq(n+1);
		qaq=ftod(f[l][r]);
		for(int j=n;j;j--)qaq[j]=1ll*qaq[j-1]*inv[j]%mod*fac[j-1]%mod;
		qaq[0]=0;
		f[l][r]=dtof(qaq);
	}
	int ans=0;
	vector<int > qaq=ftod(f[1][n]);
	for(int i=0;i<=n;i++){
		add(ans,1ll*qaq[i]*fac[i]%mod);
	}
	printf("%d\n",ans);
//	  fclose(stdin);
//    fclose(stdout);
	return 0;
}

```
不过这东西因为常数太大甚至比 $O(n^6)$ 还慢，有点神秘。
