### 思路：

因为白棋只能往右走，黑棋只能往左走；故我们可以令黑白棋之间的距离看作一堆石子。

游戏转化为：

- 每次选择任意 $1 \sim d$ 堆石子取走任意枚棋子。

是一个经典的 k-nim 游戏。

先说结论：

- 先将 $a$ 序列每个数换成**二进制**，对于二进制下第 $i$ 位，令 $s_i$ 表示 $a$ 序列中该位为 $1$ 的个数对 $k+1$ **取模**。 

- 若存在一个 $i$ 使得 $s_i \ne 0$，则**先手必胜**；否则**后手必胜**。 

证明：

- 若游戏无法进行，即 $a = \{0,0,0,0,\cdots\}$，此时定然满足 $\forall i,s_i = 0$，**故先手必败**。

- 若当前状态为**必胜态**，即 $s$ 中有些位置的值不为 $0$，需要经过一次操作使得下一个状态为**必败态**。
    
  - 考虑从**高位到低位**使得 $s_i=0$。

  - 考虑**数学归纳法**，设已经使得 $s_j = 0 (j>i)$，且已经改变了 $m$ 堆的石子数，设这 $m$ 堆石子中第 $i$ 位中 $1$ 的个数为 $a$，$0$ 的个数为 $b$（注意，这里不取模）。

  - 进行分类讨论：
      
    - 若 $a \ge s_i$：故我们需要在 $m$ 堆中找到 $s_i$ 堆第 $i$ 位为 $1$ 的堆，然后拿走第 $i$ 位的石子，即 $2^i$ 枚石子；这样会使得 $s_i \gets 0$。

    - 若 $b \ge (k+1) - s_i$：故我们需要在 $m$ 堆中找到 $(k+1)-s_i$ 堆第 $i$ 位为 $0$ 的堆，然后“添加”上第 $i$ 位的棋子；因为这些堆高位上操作过，且 $2^n \ge \sum_{i=0}^{n-1} 2^i$，故相对于总量还是减少的；也可以使得 $s_i \gets 0$。

    - 若上述两种情况都不满足，即 $a < s_i,b < (k+1) - s_i$；此时先在 $m$ 堆取出 $a$ 堆第 $i$ 位为 $1$ 的堆，然后再在这 $m$ 堆之外的堆中找 $s_i - a$ 堆第 $i$ 位为 $0$ 的堆，此时 $s_i \gets 0$；且总操作的堆数为 $m + s_i - a = b + s_i < (k+1) - s_i + s_i = k+1$，故最多操作 $k$ 堆。
   
    - 即总能经过操作使得下一个状态为**必败态**。

- 若当前状态为**必败态**，即  $s = \{0,0,0,0,\cdots\}$，则进行一次操作后肯定 $\exists i,s_i \ne 0$；因为最多进行 $k$ 次操作，故每一位上的变动的**绝对值**绝对**不超过** $k$，故下一个状态为**必胜态**。

综上，得证。

故问题可以转化为：

- 将 $n-k$ 颗棋子放在 $\frac{k}{2}$ 堆里，满足存在一个 $i$，使得二进制第 $i$ 位为 $1$ 的数量对 $(d+1)$ 取模后的值不为 $0$。

进行容斥，用总方案数减去都为 $0$ 的方案数。

考虑动态规划算法，定义 $dp_{i,j}$ 表示满足 $s_k(k>i) \bmod (d+1) = 0$，即对于二进制后 $i$ 位都为 $0$；且当前用了 $j$ 颗石子的方案数。

枚举一个 $(d+1)$ 的倍数 $l$ 进行转移，则状态转移方程为：

$$dp_{i,j - l \times (d+1) \times 2^i} \gets dp_{i,j - l \times (d+1) \times 2^i} + dp_{i+1,j} \times C_{\frac{k}{2}}^{l \times (d+1)}$$

注意要乘上在 $\frac{k}{2}$ 堆石子中选择 $l \times (d+1)$ 堆使得二进制第 $i$ 位为 $1$ 的方案数，即放入 $2^i$ 颗石子进去。

最后答案为：

$$\sum_{i=0}^{n-k} dp_{0,i} \times C_{i + \frac{k}{2}}^{\frac{k}{2}}$$

即将剩下的 $i$ 枚棋子放置到 $\frac{2}{k}+1$ 个空位中，插板法，方案数为 $C_{i+\frac{k}{2}}^{\frac{k}{2}}$。

时间复杂度为 $O(nk \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef long long ll;
const int N=1e4+10,mod=1e9+7;
inline int read(){
    int x=0,f=1;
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
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int n,k,d,t,ans;
int f[N],inv[N];
int dp[17][N];
inline int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1ll)
		  ans=(1ll*ans*a)%mod;
		a=(1ll*a*a)%mod;
		b>>=1ll;
	}
	return ans;
}
inline void init(){
	f[0]=f[1]=inv[0]=inv[1]=1;
	for(int i=2;i<N;i++)
	  f[i]=(1ll*f[i-1]*i)%mod;
	inv[N-1]=qpow(f[N-1],mod-2);
	for(int i=N-2;i>1;i--)
	  inv[i]=1ll*(i+1)*inv[i+1]%mod;
}
inline int C(int n,int m){
	if(n<m)
	  return 0; 
	return 1ll*f[n]*inv[m]%mod*inv[n-m]%mod;
}
int main(){
	init();
	n=read(),k=read(),d=read();
	t=(ceil)(log(n)/log(2));
	dp[t][n-k]=1;
	for(int i=t-1;i>=0;i--){
		for(int j=0;j<=n-k;j++){
			if(!dp[i+1][j])
			  continue;
			for(int l=0;l*(d+1)<=(k>>1)&&l*(d+1)*(1ll<<i)<=j;l++)
			  dp[i][j-l*(d+1)*(1ll<<i)]=Add(dp[i][j-l*(d+1)*(1ll<<i)],1ll*dp[i+1][j]*C(k>>1,l*(d+1))%mod);
		}
	}
	for(int i=0;i<=n-k;i++)
	  ans=Add(ans,1ll*dp[0][i]*C(i+(k>>1),k>>1)%mod);
	write((C(n,k)-ans+mod)%mod);
	return 0;
}
```
