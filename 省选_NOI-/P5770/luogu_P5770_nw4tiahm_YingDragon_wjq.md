问题要求统计长度为 $N$ 的无界单词数量，并求出字典序第 $K$ 小的无界单词。显然，一个单词有界等价于存在非平凡 border，无界即不存在这样的 border。这提示我们用 KMP 的 next 来刻画 border 的存在性。

考虑先解决计数问题。设 $f_i$ 表示长度为 $i$ 的无界单词个数。对于长度为 $i$ 的字符串，若前 $i-1$ 个字符已构成无界单词，最后一位可以是 $\text{a}$ 或 $\text{b}$，贡献 $2f_{i-1}$。但需要扣除那些在末尾恰好形成 border 的情况。可以证明，若 $i$ 为偶数且整个串由两个相同的无界单词拼接而成，则这个串有 border，且这种串恰好有 $f_{i/2}$ 个。因此 $f_i = 2f_{i-1} - [i \bmod 2=0]f_{i/2}$。预处理这个递推即可 $O(N)$ 求出所有 $f_i$。

接下来考虑求第 $K$ 小的无界单词。采用逐位确定法：从左到右枚举每一位，先假设该位填 $\text{a}$，计算以当前前缀开头的无界单词数量。如果这个数量小于 $K$，说明答案该位应填 $\text{b}$，并将 $K$ 减去填 $\text{a}$ 的方案数；否则保持 $\text{a}$ 继续确定下一位。

关键在于如何计算以某个前缀开头的无界单词数量。对当前已确定的前缀 $ans[1..k]$ 跑 KMP 求出 $nxt_i$，若 $nxt_i > 0$ 则前缀 $[1..i]$ 自身有 border，不是无界单词，记 $g_i=0$；否则 $g_i=1$。

对于 $i > k$，先用 $g_i = 2^{i-k}$ 初始化，然后容斥掉所有存在 border 的情况。枚举 border 长度 $j$，根据 $j$ 与已确定前缀的长度关系分三种情况计算 border 对应的方案数 $\omega$：若 $j \ge k$，border 完全在未确定部分，$\omega = 2^{i-2j}$；若 $j \ge i-k$，border 跨越已确定前缀，需逐位检查已确定前缀是否满足 border 的匹配条件，不满足则 $\omega=0$；否则 $\omega = 2^{i-k-j}$。从 $g_i$ 中减去 $g_j \times \omega$。最终 $g_n$ 即为以当前前缀开头的无界单词总数。

时间复杂度 $O(T \cdot N^3)$，在 $N \le 64$ 时足以通过。

细节详见代码。

```cpp
#include<bits/stdc++.h>
#define N 65
#define int unsigned long long
#define endl '\n'
using namespace std;

int t,n,k,pw[N],dp[N],nxt[N];
char ans[N];

signed main()
{
	for(int i=0;i<=64;i++){
		pw[i]=(1ull<<i);
	}
	scanf("%llu",&t);
	while(t--){
		dp[0]=1;
		for(int i=1;i<=64;i++){
			dp[i]=dp[i-1]*2;
			if(i%2==0) dp[i]-=dp[i>>1];
		}
		scanf("%llu%llu",&n,&k);
		printf("%llu\n",dp[n]);
		memset(dp,0,sizeof(dp));
		for(int k=1;k<=n;k++){
			ans[k]='a';
			int j=0;
			nxt[1]=0;
			dp[1]=1;
			for(int i=2;i<=k;i++){
				while(j&&ans[j+1]!=ans[i]){
					j=nxt[j];
				}
				if(ans[j+1]==ans[i]) j++;
				nxt[i]=j;
				dp[i]=!nxt[i];
			}
			for(int i=k+1;i<=n;i++){
				dp[i]=pw[i-k];
				for(int j=1;j<=(i>>1);j++){
					int tmp=1;
					if(j>=k) tmp=pw[i-(j<<1)];
					else if(j>=i-k){
						int p1=i-j+1,p2=1;
						for(;p1<=k;p1++,p2++){
							if(ans[p1]!=ans[p2]) tmp=0;
						}
					}
					else tmp=pw[i-k-j];
					dp[i]-=dp[j]*tmp;
				}
			}
			if(dp[n]<::k){//::k表示的是全局变量k
				ans[k]='b';
				::k-=dp[n];
			}
		}
		for(int i=1;i<=n;i++){
			printf("%c",ans[i]);
		}
		puts("");
	}
	return 0;
}
```
