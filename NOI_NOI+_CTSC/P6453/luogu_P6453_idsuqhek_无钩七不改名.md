笛卡尔树 + 树形 dp。

设 $a_i$ 表示从左往右第 $i$ 列的层数，我们可以建立关于 $a_i$ 的小根笛卡尔树。

设 $dp_{i,j}$ 表示子树 $i$ 中选取 $j$ 个点，但是不能选祖先节点所能选取到的层数的点的方案数。那么 $dp_{i,j}$ 可以由左儿子选出的 $kl(0\le kl\le j)$ 个点（即 $dp_{l_i,kl}$）和右儿子选出的 $kr(0\le kr\le kl+kr\le j)$ 个点和在当前子树可以选的 $j-kl-kr$ 个点（即 $dp_{r_i,kr}$）的方案数之乘积。

那么问题就转换为如何求当前子树可以选的方案数。

由于当前不可以选祖先能选取到的层数，那么我们可以取的层数也就为 $h_i=a_i-a_{fa_i}$。设当前子树大小为 $sz_i$，由于之前这个点所能取到的层数它的子孙是不能取的，所以我们取数的范围实际上是整棵子树的第 $(a_{fa_i}+1)\sim a_i$ 层。事实上就是一个 $h_i \times sz_i$ 的矩形。（自己脑补一下或者画个图就明白了。）

那么这个子问题转化为，在一个长为 $a$，宽为 $b$ 的矩形选 $k$ 个点的方案数。我们可以先选出 $k$ 列，方案数为 $C_a^k$，然后选出 $k$ 行填入这 $k$ 列，但是注意填入是有序的，所以方案数为 $A_b^k$。

于是得出 dp 方程式：

$$
dp_{i,j}=\sum dp_{l_i,kl}\times dp_{r_i,kr}\times C_{sz_i}^{j-kl-kr}\times A_{h_i}^{j-kl-kr}
$$

~~就，感性理解一下吧。~~

### 代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=505,mod=1e9+7,M=1000005;

int n,k,a[N];
int l[N],r[N],rt;
int st[N],tp;
int sz[N],h[N];
long long dp[N][N],c[M],inv[M];

int read(){
	int f=1,k=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		k=k*10+ch-'0';
		ch=getchar();
	}
	return f*k;
}

long long ct(int nn,int mm){
	if(mm>nn)return 0;
	return c[nn]*inv[nn-mm]%mod*inv[mm]%mod;
}

void dfs(int x){
	if(!x)return;
	h[l[x]]=a[l[x]]-a[x];
	h[r[x]]=a[r[x]]-a[x];
	dfs(l[x]);dfs(r[x]);
	sz[x]=sz[l[x]]+sz[r[x]]+1;
	dp[x][0]=1;
//	cout<<x<<" "<<h[x]<<" "<<sz[x]<<'\n';
	for(int i(min(k,sz[x]));i;--i){
		//	cout<<x<<":" <<i<<" "<<min(i,h[x])<<'\n';
		for(int kk(min(i,h[x]));kk>=0;--kk)
			for(int j(kk);j<=i;++j){
				dp[x][i]=(dp[x][i]+dp[l[x]][j-kk]*dp[r[x]][i-j]%mod*ct(sz[x]-i+kk,kk)%mod*ct(h[x],kk)%mod*c[kk]%mod)%mod;
				//cout<<i<<" "<<kk<<" "<<j-kk<<" "<<i-j<<" --> "<<dp[x][i]<<'\n';
			}
	}
	return;
}

void init(){
	dp[0][0]=1;
	c[0]=1;inv[0]=inv[1]=1;
	for(int i(1);i<=1000000;++i)c[i]=c[i-1]*i%mod;
	for(int i(2);i<=1000000;++i)inv[i]=((-mod/i*inv[mod%i])%mod+mod)%mod;
	for(int i(2);i<=1000000;++i)inv[i]=inv[i]*inv[i-1]%mod;
	h[rt]=a[rt];
	return;
}

int main(){
	n=read();k=read();
	for(int i(1);i<=n;++i){
		a[i]=read();
		while(tp&&a[st[tp]]>a[i])--tp;
		if(tp){
			l[i]=r[st[tp]];
			r[st[tp]]=i;
		}
		else{
			l[i]=rt;
			rt=i;
		}
		st[++tp]=i; 
	}
	init();
	dfs(rt);/*cout<<rt<<'\n';
	for(int i(1);i<=n;++i){
		for(int j(0);j<=k;++j)cout<<dp[i][j]<<' ';
		puts("");
	}puts("***");
	for(int i(1);i<=k;++i){
		for(int j(0);j<=k;++j)cout<<c[i][j]<<' ';
		puts("");
	}*/
	printf("%lld",dp[rt][k]);
	//cout<<'\n'<<inv[2]<<" "<<c[3]<<" "<<ct(3,2)<<'\n';
	return 0;
}
```

~~温馨提醒，这里不能直接用快速幂或者 exgcd 求阶乘的逆元，我因为这个调半天……~~
