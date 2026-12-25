学随机化要求我们做 P6688，做完 P6688 之后把这场月赛的前五题都补了。

:::info[Hint 1]

如果只知道一个括号序列的右括号数量和前缀和（定义左括号为 $1$，右括号为 $-1$）的 $\min$，如何求这个括号序列的答案？如何求有多少个这样的括号序列？

:::

:::info[Hint 2]

右括号数相同的序列出现的概率相同吗？

:::

:::info[Hint 3]

用概率 dp 计算 Hint 2 的概率。

:::

~~自认为比自己看到的 Hint 自动机给的 Hint 有用。~~

感觉 $3$ 个 Hint 的思路是倒着做题顺序给的。

当我们知道一个括号序列的右括号数量和前缀和的 $\min$ 时，$\min$ 点（如果有多个就取第一个）左边会废弃掉 $0-\min=\min$ 个右括号，令最后的前缀和为 $lst$，则 $\min$ 点右边会废弃掉 $lst-\min$ 个左括号。剩下的就是有用的答案。

至于计数，可以考虑 [P1641 [SCOI2010] 生成字符串](https://www.luogu.com.cn/problem/P1641)的 trick。但是本题的这部分不是前缀和 $\ge 0$，所以要找的对称轴并不是 $-1$，而是 $\min-1$。（这里的 $\min\le0$）

为什么这里的反射是对的呢？我们可以把最后一个零点之前的线沿对称轴翻转，然后就变成了相同原点的情况。

不难发现，**右括号数相同的序列出现的概率一定相同**。设 $dp_{i,j}$ 代表目前还有 $i$ 的权值且有 $j$ 的右括号数目的概率。（以下的 $\gets$ 均表示前者加上后者）

如果选右括号翻转为左括号：

$$dp_{i,j-1}\gets dp_{i,j}\times \frac{n-j}n$$

否则：

$$dp_{i-1,j+1}\gets dp_{i,j}\times \frac jn$$

时间复杂度 $O(n^2)$。注意右括号相同的方案数很大，不能预处理逆元。

```cpp
#include<bits/stdc++.h>
#define int long long
#define mp(a,b) make_pair(a,b)
using namespace std;

inline int read(){
	int a=0,b=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')	b=-1;
		c=getchar();
	}
	while(isdigit(c)){
		a=(a<<1)+(a<<3)+(c-'0');
		c=getchar();
	}
	return a*b;
} 
inline void write(int x){
	if(x<0)	putchar('-'),x=-x;
	if(x>=10)	write(x/10);
	putchar(x%10+48);
}
inline void write1(int x){
	write(x),putchar(' ');
}
inline void write2(int x){
	write(x),putchar('\n');
}
const int mod=998244353;

inline int qpow(int x,int y){
	if(y==0)	return 1;
	if(y==1)	return x;
	int ret=qpow(x,y/2);
	ret=ret*ret%mod;
	if(y&1)	ret=ret*x%mod;
	return ret;
}
int jc[1919810],inv[1919810];
void init(){
	jc[0]=inv[0]=1;
	for(int i=1;i<=1000000;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	inv[1000000]=qpow(jc[1000000],mod-2);
	for(int i=1000000;i>=1;i--){
		inv[i-1]=inv[i]*i%mod;
	}
}
int mol(int x,int y){
	return x*inv[y]%mod*jc[y-1]%mod;	//代表这里的值  
}
int C(int x,int y){
	if(x<0||y<0||y>x)	return 0;
	return jc[x]*inv[y]%mod*inv[x-y]%mod;
}
int n,k; 
int dp[3*2026][3*2026];	//其实是 2020 年的比赛？ 
//dp[i][j] 代表的是还剩 i 的权值 然后有 j 个右括号的概率 
//然后去转移 注意转移的顺序  
#undef int
int main(){
	#define int long long
	init();
//	cout<<mol(1,3)<<endl; 
	n=read(),k=read(); 
	dp[k][0]=1;
	/*
	考虑它的转移方程 然后再决定转移顺序 是不是和某天校考一摸一样？
	dp[i-1][j+1] 把一个左括号变成右括号  
	dp[i][j-1]   把一个右括号变成左括号  
	*/
	for(int i=k;i>=1;i--){
		for(int j=n;j>=0;j--){
			dp[i-1][j+1]+=dp[i][j]*mol(n-j,n)%mod;
			if(j!=0)	dp[i][j-1]+=dp[i][j]*mol(j,n)%mod;
		}
	} 
	for(int i=0;i<=n;i++){
//		cout<<'!'<<i<<' '<<dp[0][i]<<endl;
	}
	int include13=0;
	for(int i=0;i<=n;i++){
		//i 枚举的是右括号的数量 
		int L=n-i,R=i;	//代表两侧括号的数量 
		int lst=L-R;	//代表最终会停留在的位置 
//		cout<<'!'<<i<<' '<<dp[0][i]<<'*'<<L<<' '<<R<<' '<<lst<<endl;

		int a=qpow(C(L+R,L),mod-2);
		for(int j=-R;j<=min(lst,0ll);j++){
			//j 是我们要枚举的最小值 
			//考虑差分的去做 
			
			//坐标：  (0,0) -> (L+R,L-R)
			//翻转后：(2(j-1),0) -> (L+R,L-R) 
			
			int now=(C(L+R,L)-C(L+R,L-(j-1))+mod)%mod;	//这里选 j-1 的值来 就是增大的这里的效益 
			int nxt=(C(L+R,L)-C(L+R,L-j)+mod)%mod;
			now-=nxt,now+=mod,now%=mod;
//			cout<<'#'<<i<<' '<<j<<' '<<now<<endl;
//			include13+=dp[0][i]*
			//还有一个问题就是如何计算贡献 
			int _=n-(0-j)-(lst-j);
//			_+=114514*mod,_%=mod;
			include13+=dp[0][i]*_%mod*now%mod*a%mod;
			include13%=mod; 
//			cout<<'#'<<i<<' '<<j<<' '<<now<<' '<<_<<'|'<<n<<' '<<0-j<<' '<<lst<<endl;
		} 
	} 
	write(include13);
	return 0;
}//一定要挽回罗琪钧的遗憾啊，一定会挽回罗琪钧的遗憾的！ 
```
