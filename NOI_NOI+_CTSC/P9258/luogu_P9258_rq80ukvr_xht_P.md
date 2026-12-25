![](https://cdn.luogu.com.cn/upload/image_hosting/6m1z8din.webp)

有图有真相。

不过起码是过了题，为了感谢它，决定写一篇题解。

## 思路

题意说人话就是给你 $n$ 个括号串，你要对于每个括号串对 $(s_i,s_j)$ 求出括号串 $s_i+s_j$ 有多少个本质不同的合法括号子序列。

首先考虑如果只有一个串，要求对它的子序列计数怎么做。

这是个经典问题，设 $f_{i,j,0/1}$ 表示考虑了前 $i$ 个位置，将左括号视为 $+1$ 右括号视为 $-1$ 当前的前缀和，当前末尾是左括号 / 右括号的方案数。

对于第 $i$ 个括号 $c_i$，若它是左括号，那么有：

$$$f_{i,j,0}=f_{i-1,j-1,0}+f_{i-1,j-1,1}$$$

$$$f_{i,j,1}=f_{i-1,j,1}$$$

对于右括号同理，同时第一维实现时是可以压掉的。视实现的不同肯定要在第三维增设一个状态表示当前还没取括号。

不会算重的原因是按这套 DP，每决策到一个位置，我们都会强行先把它选上，因此计数中会尽可能选取靠右的位置，这保证了我们最终计到的序列一定都是本质不同的。

接下来考虑原问题，这个朴素的做法单次是 $O(n^2)$，再加上有 $O(n^2)$ 次询问，最终的复杂度是 $O(n^4)$。这难以通过，且朴素的 DP 做法已很难再有优化空间了。

而独特的询问生成方式启发我们对原串进行预处理，这样在询问时只需要 $O(n)$ 合并信息即可。

对于预处理，我们依然考虑尽可能让每个括号往后选，先可以对于每个串处理出其对应的 $f$。

考虑往后面拼上另一个括号串的本质，我们依然将左括号视为 $+1$，右括号视为 $-1$，这相当于是在前一个串中找出了半个合法括号子序列，其总和为 $k$。将后一个串 `reverse` 并 `flip`，找出剩下半个合法括号子序列，其总和也为 $k$。然后把这两个串拼起来就可以得到一个合法括号子序列。

那么理论我们只需要对于每个串正着预处理一遍 $f$，再倒着预处理一遍 $g$，最后询问时枚举 $k$，乘法原理合并两边就可以了。

但事实上并不行，这就是我第一个犯唐的点，存在一些情况，可以把左边的一个后缀移到右边，这样两边的和仍然是相等的，串也依然是本质不同的，但是最后拼出来的答案会重复。

我们思考问题的本质，因为我们对于后半段串处理的时候是 `reverse` 过的，也就是说我们钦定了它把括号尽量往前放，这明显有问题。

这就是我第二个犯唐的点，这事实上没有问题，因为我们实际上只关心方案数，而钦定往前放和钦定往后放得到的本质不同合法子序列数是相等的，这样就意味着本质上我们还是可以认为它是钦定往后放的。

有点汗流浃背了，但我们很快发现了最核心的问题，就是尽管二者都钦定自己这部分的括号都尽量往后选，但没有对最终合并出来的串有所保证，这才导致了它计数重复。

从来源上拆解一下答案，发现本质不同的括号子序列可分为两类，一类是只需要后半个串就能得到的，还有一类是跨越两个串的。

对于前者，我们直接使用 $f$ 数组计算。对于后者，我们发现这种情形下，后半个串中，选子序列一定是选满的，也就是按照能往后放尽量往后放的策略，不存在某个没选任何位置进子序列的前缀中有两类括号。

我们考虑更改 $g$ 数组的定义，它现在表示从后往前考虑，尽量把子序列中的括号往后选，一直到目前的位置都选满的情况下有多少个本质不同的子序列。

转移参考 $f$，但是我们发现由于它将过程倒过来了，所以我们并不好确定我们到底有没有往后选满。

相信聪明的你应该已经发现了，我们应用延迟决策的技巧，可以将 $0/1$ 这一维状态也倒过来，我们认为它表示处理完了某个后缀时，希望下一个加进子序列的括号是左括号 / 右括号。

那么这样我们就可以处理最终的合并了，按照定义实现不难，读者自行解决。

## 做法

按照思路直接实现，细节处理并不困难，如有需要可以参考代码，但是我的实现比较垃圾，可能比我讲得要麻烦一些。

单串预处理复杂度是 $O(n^2)$，单次合并计算答案复杂度是 $O(n)$。

时间复杂度：$O(n^3)$

## 代码

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define LDB long double
#define LL long long
#define ULL unsigned long long
#define comp complex<double>
#define int long long
//#define int __int128
const int mod=1e9+7;
//const int mod=998244353;
const LL inf=0x3f3f3f3f,INF=0x3f3f3f3f3f3f3f3f,Inf=0x66ccff66ccff;
const double pi=acos(-1);
namespace FastIO{
	inline int read(int mod=0){
		int x=0,f=1;char ch=getchar();
		if(mod==0){while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}}
		else{while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x*10%mod+ch-48)%mod;ch=getchar();}}
		return x*f;}
	void _write(int x){if(!x)return;_write(x/10),putchar('0'+x%10);}
	inline void write(int x){
		if(x==0){putchar('0');return;}
		else if(x<0)putchar('-'),x=-x;
		_write(x);}
}
namespace FlushIO{
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
	inline int read(){
		int x=0,f=1;char ch=getchar();
		while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
		return x*f;}
	#undef getchar
}//8(:D
using namespace FastIO;
//using namespace FlushIO;
using namespace std;
vector<int>vec[605];
int f[605][605][3],g[605][605][2],tmp[605],tmp1[605][2];
signed main(){
	int n=read(0);
	for(int i=1;i<=n;++i){
		string str;cin>>str;
		for(char ch:str){
			if(ch=='L')vec[i].push_back(1);
			else vec[i].push_back(-1);
		}
		f[i][0][1]=1;
		for(int j=0;j<(int)vec[i].size();++j){
			for(int k=0;k<=j+1;++k){
				if(vec[i][j]==1&&k==0||vec[i][j]==-1&&k==j+1)continue;
				tmp[k]=(f[i][k-vec[i][j]][0]+f[i][k-vec[i][j]][1]+f[i][k-vec[i][j]][2])%mod;
			}for(int k=0;k<=j+1;++k)f[i][k][vec[i][j]+1]=tmp[k],tmp[k]=0;
		}
		g[i][0][0]=1;
		for(int j=(int)vec[i].size()-1;j>=0;--j){
			for(int k=0;k<=(int)vec[i].size()-j;++k){
				if(vec[i][j]==-1&&k==0||vec[i][j]==1&&k==(int)vec[i].size()-j)continue;
				if(vec[i][j]==-1){
					tmp1[k][0]=g[i][k-1][0];
					tmp1[k][1]=(g[i][k-1][0]+g[i][k][1])%mod;
				}
				else{
					tmp1[k][0]=(g[i][k+1][1]+g[i][k][0])%mod;
					tmp1[k][1]=g[i][k+1][1];
				}
			}for(int k=0;k<=(int)vec[i].size()-j;++k){
				g[i][k][0]=tmp1[k][0],tmp1[k][0]=0;
				g[i][k][1]=tmp1[k][1],tmp1[k][1]=0;
			}
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=n;++j){
			int ans=f[j][0][0];
			for(int k=0;k<=(int)min(vec[i].size(),vec[j].size());++k)
				ans=(ans+f[i][k][0]*g[j][k][0]%mod+f[i][k][2]*g[j][k][1]%mod)%mod;
			printf("%lld ",ans);
		}printf("\n");
	}
	return 0;
}
```
