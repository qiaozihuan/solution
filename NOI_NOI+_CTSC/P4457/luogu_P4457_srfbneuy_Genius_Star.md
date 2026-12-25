**这篇题解相当于其他题解会详细很多，讲的很细。**

### 题面翻译：

**以下内容来自 [@oisdoaiu](https://www.luogu.com.cn/user/56825)，感觉是说这题最好的题意了。**

你有 $p$ 滴血，满血 $n$ 滴，进行很多个回合：

- 先是 $\frac 1{m+1}$ 的概率增加 $1$ 血，已经满血则概率为 $0$。

- 然后是 $k$ 次判定，每次判定 $\frac 1{m+1}$ 的概率减少 $1$ 血，已经死了则概率为 $0$。

问期望几个回合没血（第 $ans$ 个回合没完就死了算第 $ans$ 个回合）



#### 思路：


- 因为每轮扣血跟当前血量是无关的，所以我们考虑求一下 $f_i$，表示扣 $i$ 滴血的概率。

- 其实挺简单的，因为只有不扣血和扣血这两种可能，只有进行 $i$ 次扣血操作，和 $i-k$ 次不扣血操作，两种和为 $(\frac{1}{m+1})^i \times (\frac{m}{m+1})^{k-i}$（每次不扣血的概率为 $\frac{m}{m+1}$）。

- 然后这 $i$ 次扣血操作可以在 $k$ 次操作中任意排，其方案数为 $C_k^i$，则得到：

$$f_i=(\frac{1}{m+1})^i \times (\frac{m}{m+1})^{k-i} \times C_k^i$$

- 这个东西可以先预处理阶乘 $O(k)$，然后 $O(n \log k)$ 的时间复杂度可以将 $f$ 求出来。

- 然后看一下能不能优化一下，由 $f_{i-1}$ 转移过来，将式子拆一下：

$$\frac{f_i}{f_{i-1}}=\frac{(\frac{1}{m+1})^i \times (\frac{m}{m+1})^{k-i} \times C_k^i}{(\frac{1}{m+1})^{i-1} \times (\frac{m}{m+1})^{k-i+1} \times C_k^{i-1}}$$

$$=\frac{(\frac{1}{m+1}) \times C_k^i}{(\frac{m}{m+1}) \times C_k^{i-1}}$$

$$=\frac{(\frac{1}{m+1}) \times (\frac{k!}{(k-i)! \times i!})}{(\frac{m}{m+1}) \times (\frac{k!}{(k-i+1)! \times (i-1)!})}$$

$$=\frac{(\frac{1}{m+1}) \times (k-i+1)}{(\frac{m}{m+1}) \times i}$$

$$=\frac{k-i+1}{i} \times \frac{1}{m}$$

- 得到：

$$f_i=f_{i-1} \times \frac{k-i+1}{i} \times \frac{1}{m}$$

- 初始为：

$$f_0=(\frac{1}{m+1})^0 \times (\frac{m}{m+1})^{k} \times C_k^0$$

$$=(\frac{m}{m+1})^{k}$$


- 然后看看怎么求期望回合数，很明显，设 $dp_i$ 为 $i$ 滴血时血量到达 $0$ 的期望回合数。

- 转移的话，每轮可以减的血量在 $(i-k) \sim 0$ 之间，即我们枚举一个可能到达的血量 $j$，那么有两种可能：

   1. 加 $1$ 滴血，减去 $i-j+1$ 滴血，概率为 $\frac{1}{m+1} \times f_{i-j+1}$。
   
   2. 不加血，减去 $i-j$ 滴血，概率为 $\frac{m}{m+1} \times f_{i-j}$。

- 那么得到状态转移方程：

$$dp_i=(\frac{1}{m+1} \times \sum\limits_{j=0}^{i+1} dp_{j} \times  f_{i-j+1}+\frac{m}{m+1} \times \sum\limits_{j=0}^i dp_j \times f_{i-j})+1$$

- 因为如果血量为 $n$ 了，那么不能进行 $+1$ 血量操作了，那么状态转移方程为：

$$dp_n=(\sum\limits_{j=0}^n \times dp_j \times f_{n-j})+1$$

- 因为这个需要用到后面的 $i+1$ 转移过来，所以不能直接转移，进行移项考虑 **高斯消元法**：

$$dp_i-(\frac{1}{m+1} \times \sum\limits_{j=0}^{i+1} dp_{j} \times  f_{i-j+1}+\frac{m}{m+1} \times \sum\limits_{j=0}^i dp_j \times f_{i-j})=1$$

$$dp_n-(\sum\limits_{j=0}^n \times dp_j \times f_{n-j})=1$$

- 然后可以 $O(n^3)$ 做这个题，可以得到 50pts。（可能是我的代码比较丑，只得了 40pts）

- 提几个点：

- 当 $k=0$ 时，显然血量只能增加，输出 $-1$。

- 当 $m=0$ 时，显然每次加血和减血操作都是直接对自己生效的。

- 在这种情况下，如果 $k=1$，就是先 $+1$ 滴血，然后再 $-1$ 滴血，这样就无限循环了，输出 $-1$；否则的话，可以直接暴力计算回合数。

- [$O(n^3)$ 算法代码。](https://www.luogu.com.cn/paste/9o1ypcy8)

- 然后看一下能不能优化一下，

- 发现得到的增广矩阵（转化为 $0/1$ 矩阵，有值为 $1$，否则为 $0$）：

$$[1,1,1,\cdots,0,0,\cdots,0,0]$$

$$\cdots$$

$$[0,0,0,\cdots,0,0,\cdots,1,1]$$

- 即所有的 $1$ 都是在一起的，且对于第 $i$ 行的矩阵，只有第 $i+1$ 的值为 $1$，所以如果从最后一行的最后一列开始消，只有上一行的值当前列中有值，所以高斯消元的时候可以从最底下开始消元，每次只需要将上一行的值消成 $0$ 就可以了。

- 时间复杂度：$O(T \times N^2)$。

**注意一下我的错误：不要每次测试数据结束后用 ``memset`` 清空，这样会导致你写的是正解也会只有 50pts，会超时，只需要对于当前修改的值重新清空一下即可。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll N=1505,mod=1e9+7;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll T,n,p,m,k;
ll f[N],x[N];
ll a[N][N];
ll qpow(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1ll)
		  ans=(ans*a)%mod;
		a=(a*a)%mod;
		b>>=1ll;
	}
	return ans;
}
void GAUSS(){
	for(int i=1;i<=n;i++){
        if(!a[i][i]){
        	swap(a[i],a[i-1]);
            continue;
        }
		ll t=qpow(a[i][i],mod-2);
		for(int j=i;j<=(n+1);j++)
		  a[i][j]=(a[i][j]*t)%mod;
		ll j=i+1;
		if(!a[j][i])
		  continue;
		t=a[j][i];
		for(int k=i;k<=(n+1);k++){
			if(!a[j][k])
			  continue;
			a[j][k]=(a[j][k]-((t*a[i][k])%mod)+mod)%mod;
		}
	}
	x[n]=a[n][n+1];
	for(int i=(n-1);i>=1;i--){
		ll sum=a[i][n+1];
		for(int j=n;j>=(i+1);j--)
		  sum=(sum-((a[i][j]*x[j])%mod)+mod)%mod;
		x[i]=sum;
	}
}
void solve(){
	n=read(),p=read(),m=read(),k=read();
	if(!k){
		puts("-1");
		return ;
	}
	if(!m){
		if(k==1){
			puts("-1");
			return ;
		}
		else{
			ll ans=0;
			for(;p>0;){
				if(p<n)
				  p++;
				p-=k;
				ans++;
			}
			write(ans);
			putchar('\n');
		}
		return ;
	}
	ll t=qpow(m+1,mod-2),g=qpow(m,mod-2);
	f[0]=qpow((m*t)%mod,k);
	for(int i=1;i<=min(n,k);i++)
	  f[i]=(f[i-1]*(((((k-i+1)*qpow(i,mod-2))%mod)*g)%mod))%mod;
	for(int i=1;i<n;i++){
		for(int j=1;j<=i;j++) 
		  a[i][j]=(((((f[i-j]*m)%mod)+f[i-j+1])%mod)*t)%mod;
		a[i][i+1]=(f[0]*t)%mod;
		a[i][i]=(a[i][i]-1+mod)%mod;
	}
	for(int i=1;i<=n;i++){
		a[i][n+1]=mod-1;
		a[n][i]=f[n-i];
	}
	a[n][n]=(a[n][n]-1+mod)%mod;
	reverse(a+1,a+n+1);
	for(int i=1;i<=n;i++)
	  reverse(a[i]+1,a[i]+n+1);
	GAUSS();
	write(x[n-p+1]);
	putchar('\n');
    for(int i=1;i<=min(n,k);i++)
	  f[i]=0;
    for(int i=1;i<=n;i++)
	  for(int j=1;j<=n+1;j++)
	    a[i][j]=0;
}
int main(){
	T=read();
	while(T--)
	  solve();
	return 0;
}
```
