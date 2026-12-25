> 建议阅读 [ShootingStar0721 的题解](/article/sd499grh)，代码、思路更清晰喵

出题人题解。

题意可以简单地转化为，在所有长为 $n$ 的合法等比数列里，找一个与原序列相同位置最多的。

## Observation

结论：$n > 64$ 时，$r$ 只能是 $1$ 或 $-1$。

我们考虑证明。首先数组内元素均为非零整数，因此 $r$ 可以写成分数 $\frac pq$（$p,q$ 为整数，$q > 0$，$\gcd(|p|,q)=1$）。

显然当 $r \neq 1 \land r \neq -1$ 时，$[|p|>1] + [q>1] \neq 0$。

设最终等比数列为 $s$。

- 若 $q>1$，因为 $s_i = s_1 \times \frac{p^{i-1}}{q^{i-1}}$ 需要是整数，所以 $q^{i-1} \mid s_1$，所以 $2^{i-1} \leq |s_1| \leq 2^{63} \implies 2^{n-1} \leq |s_1| \leq 2^{63} \implies n \leq 64$；
- 否则 $q = 1, |P| > 1$，此时 $|s_n|=|s_1| \times |p|^{n-1} \geq 2^{n-1} \implies n \leq 64$。

原结论得证。因此当 $n > 64$ 时，只需要判断 $r = 1$ 或 $-1$ 即可。

## $\bm{r=1}$

显然选择众数是最优的，你可以把其他数全部改成这个众数，改成其他的都不会更优。

## $\bm{r=-1}$

修改后的序列需要形如 $-C,C, -C, C , \dots$，其中 $C$ 为常数。

如果第 $i$ 个位置不修改，则必须有 $a_i=C \times (-1)^i$，等价于 $a_i \times (-1)^i = C$。

所以我们记一个 $b_i = \begin{cases} -a_i & i \bmod 2 = 1 \\ a_i & i \bmod 2 = 0 \end{cases}$。然后就跟 $r=1$ 一样了。

## $\bm{n \leq 64}$

我们可以直接暴力枚举两个被保留的位置 $i,j\ (i < j)$，并假设最终的等比数列中，这两个位置都没有被修改，然后我们从这两个数反推出 $r$，再进行验证即可。

### 反推 $\bm{r}$

我们记 $\lvert \frac{a_j}{a_i} \rvert = \frac xy$，$|r| = \frac pq$，其中 $\gcd(x,y) = \gcd(p,q) = 1$。

此时应当满足 $p^{j-i} = x, q^{j-i} = y$，因此我们只需要求 $x$ 和 $y$ 的 $d$ 次根，就能得到 $p,q$。如果开根出来不是整数，那就不合法。

由于本题数据范围比较大，开根建议使用二分，浮点数有较大的精度误差。

得到 $|r|$ 之后还没完，要判断它的正负性。考虑分类讨论：

- 若 $(j-i) \bmod 2 = 1$，$r^{j-i}$ 的符号与 $r$ 相同：
    - 若 $a_i,a_j$ 同号，则 $r = \frac pq$；
    - 否则 $r = -\frac pq$。
- 否则（$(j-i) \bmod 2 = 0$），$r^{j-i}$ 一定非负：
    - 若 $a_i,a_j$ 同号，则 $r = \pm \frac pq$（二者皆有可能）；
    - 否则没有合法的 $r$。

### 还原数列

得到 $r$ 之后，我们从 $a_i$ 往左推，$a_j$ 往右推，然后随便一边往中间推，就可以得到整个数列，只涉及${}\times r$ 和${}\div r$，也就是${}\times \frac pq$ 和${}\times \frac qp$。

如果还原出来不是整数，或者不在 $[-2^{63}, 2^{63})$ 内，这个数列就不合法，不计算答案。否则计算最少修改次数（就是与原数列不同的位置数）。

### 为什么只枚举两个位置是对的

设最优答案对应的等比数列为 $s$，我们这里只考虑 $r \neq -1 \land r \neq 1$。（$r = 1 \lor r = -1$ 可以用前面提到的方法处理）

如果这个方案只保留了 $< 2$ 个原位置，那么修改次数至少是 $n-1$。但是一个序列众数出现次数至少为 $1$，全部改成这个数（$r=1$）修改次数最多是 $n-1$，也就是说保留 $< 2$ 个原位置一定不优。

如果保留 $\geq 2$ 个原位置，一定会被枚举两个位置的时候考虑到，因为我们可以根据两个位置推断出 $r$。

### 代码

有一些实现细节，可以参考。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define int __int128
#define rep(i,a,b) for(int i(a);i<=(b);++i)
#define req(i,a,b) for(int i(a);i>=(b);--i)
using namespace std;
char buf[1<<23],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
template<typename TP> inline TP read(TP &num)
{
	TP x=0;
	int f=0;
	char ch=getchar();
	while(ch<48||ch>57) f|=ch=='-',ch=getchar();
	while(48<=ch&&ch<=57) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return num=f?-x:x;
}
template<typename ...Args> inline void read(Args &...args)
{
	(read(args),...);
}
template<typename TP> inline void write(TP x)
{
	(x<0)?(putchar('-'),x=-x):0;
	(x>9)?(write(x/10),0):0;
	putchar((x%10)^48);
}
template<typename TP> inline void writeln(TP x)
{
	write<TP>(x);
	puts("");
}
int int128_gcd(int a,int b){return !b?a:int128_gcd(b,a%b);}
inline int int128_abs(int x){return x<0?-x:x;}
int T,n;
inline int kthrt(int n,int k)
{
	if(k==1) return n;
	if(k>63)
	{
		if(n==1) return 1;
		if(n==-1&&k%2) return -1;
		return 0;
	}
	if(n<0&&k%2==0) return 0;
	int l=1,r=3037000500,rt=0;
	while(l<=r)
	{
		int mid=l+(r-l)/2;
		int res=1,ok=1;
		rep(_,1,k) if(__builtin_mul_overflow(res,mid,&res)||res>int128_abs(n)){ok=0;break;}
		if(!ok||res>int128_abs(n)) r=mid-1;
		else rt=mid,l=mid+1;
	}
	return n>0?rt:-rt;
}
signed main()
{
	read(T);
	while(T--)
	{
		read(n);vector<int> a(n);
		for(auto &x:a) read(x);
		if(n<=2) {puts("0");continue;}
		int ans=0;
		vector<int> b=a;
		sort(b.begin(),b.end()),b.erase(unique(b.begin(),b.end()),b.end());
		vector<int> freq(n*2+3,0);
		for(auto &x:a) ++freq[lower_bound(b.begin(),b.end(),x)-b.begin()+1];
		ans=n-*max_element(freq.begin(),freq.end());
		fill(freq.begin(),freq.end(),0);
		b.clear();
		for(auto x:a) b.push_back(x+n+1),b.push_back(-x+n+1);
		sort(b.begin(),b.end()),b.erase(unique(b.begin(),b.end()),b.end());
		auto gen=[&](int x){return lower_bound(b.begin(),b.end(),x)-b.begin()+1;};
		rep(i,0,n-1) ++freq[gen(((i&1)?a[i]:-a[i])+n+1)];
		ans=min(ans,n-*max_element(freq.begin(),freq.end()));
		if(n<=64)
		{
			rep(i,0,n-1) rep(j,i+1,n-1)
			{
				int aai=int128_abs(a[i]),aaj=int128_abs(a[j]),g=int128_gcd(aai,aaj),x=aaj/g,y=aai/g,gap=j-i,p=kthrt(x,gap),q=kthrt(y,gap);
				if(!p||!q||p==q) continue;
				bool sgn=(a[i]>0)==(a[j]>0);
				vector<pair<int,int>> cand;
				if(gap%2)
				{
					if(sgn) cand.emplace_back(p,q);
					else cand.emplace_back(-p,q);
				}
				else
				{
					if(!sgn) continue;
					cand.emplace_back(p,q);
					cand.emplace_back(-p,q);
				}
				for(auto [P,Q]:cand)
				{
					int ok=1;
					vector<int> seq(n);
					seq[i]=a[i];
					req(k,i-1,0)
					{
						int pre=seq[k+1];
						if(pre%P!=0){ok=0;break;}
						int nxt=pre/P*Q;
						if(nxt>9223372036854775807ll||nxt<-(__int128)(9223372036854775808ull)){ ok=0;break;}
						seq[k]=nxt;
					}
					if(!ok) continue;
					rep(k,i+1,n-1)
					{
						int pre=seq[k-1];
						if(pre%Q!=0){ok=0;break;}
						int nxt=pre/Q*P;
						if(nxt>9223372036854775807ll||nxt<-(__int128)(9223372036854775808ull)){ ok=0;break;}
						seq[k]=nxt;
					}
					if(!ok) continue;
					int need=0;
					rep(k,0,n-1) need+=seq[k]!=a[k];
					ans=min(ans,need);
				}
			}
		}
		writeln(ans);
	}
	return 0;
}
```
:::

题外话：本题数据是真的难造，欢迎提交 hack。
