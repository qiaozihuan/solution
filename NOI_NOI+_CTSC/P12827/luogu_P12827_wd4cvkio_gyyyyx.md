首先注意到题目里的两种询问都要求的是取**偶数**个数的异或和。

根据异或的性质不难想到可以先求出相邻两个数的异或和，这样相当于取数个数没有限制了。

又由于是取任意个数，并且有区间限制，想到可以用前缀线性基，把询问离线按右端点从小到大依次加数，每次加数记录时间戳，同时贪心的把时间戳小的替换成时间戳大的即可。

第二种询问时简单的，线性基最基础的应用，贪心的从高位往低位取，能异或出更大的数就取，否则不取即可。

对于第一种询问，根据线性基的性质，可以证明对于每一个这段区间能构造出的异或和，其构造的方案数是相等的。

并且由于线性基中任意若干数的异或和都不相同，这样我们只需要知道线性基中能构造出的异或和里有多少个是小于等于 $x$ 的，然后答案乘上 $2^{r-l+1-siz}$ 即可，其中 $siz$ 为线性基大小。

依旧是贪心，从高位开始取，并用一个 $cur$ 记录当前能达到的最大的不超过 $x$ 的数，开始分类讨论。

（下面说的能去指的是线性基中该位有数且时间戳大于等于询问的左端点，$sum_i$ 表示线性基中前 $i$ 位能取的数的个数）

- 若该位能取

  -  若 $x$ 该位为 $1$

     - 若 $cur$ 该位为 $1$

       如果取了该位，则后面无论如何取都不会超过 $x$，答案加上 $2^{sum_{i-1}}$；如果不取该位，则该位顶满，继续往后处理。

     - 若 $cur$ 该位为 $0$
   
       如果取了该位，则该位顶满，继续往后处理；如果不取该位，则后面无论如何取都不会超过 $x$，答案加上 $2^{sum_{i-1}}$

  -  若 $x$ 该位为 $0$

     - 若 $cur$ 该位为 $1$

       那么必须取该位，否则后面无论如何取都会超过 $x$，且该位一定顶满，继续往后处理。

     - 若 $cur$ 该位为 $0$
   
       那么必须不取该位，否则后面无论如何取都会超过 $x$，且该位一定顶满，继续往后处理。

- 若该位不能取

  -  若 $x$ 该位为 $1$

     - 若 $cur$ 该位为 $1$

       该位顶满，继续往后处理。

     - 若 $cur$ 该位为 $0$
   
       该位一定顶不满，则后面无论如何取都不会超过 $x$，答案加上 $2^{sum_{i-1}}$ 并直接退出循环

  -  若 $x$ 该位为 $0$

     - 若 $cur$ 该位为 $1$

       由于该位无法操作，则后面无论如何取都会超过 $x$，直接退出循环。

     - 若 $cur$ 该位为 $0$
   
       该位顶满，继续往后处理。
   
循环结束，如果不是强制退出循环，说明 $cur$ 一定满足条件且尚未被统计，答案加一即可。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define mod 1000000007
#define N 500005
using namespace std;
int T,n,q,a[N],ans[N];LL pw[N];
vector <array <int,4> > Q[N];
int b[35],p[35],sum[35];
inline void Insert(int x,int y){
	for(int i(30);~i;--i)
		if(x>>i&1){
			if(!b[i]){
				b[i]=x;p[i]=y;
				break;
			}
			if(p[i]<y){
				swap(b[i],x);
				swap(p[i],y);
			}
			x^=b[i];
		}
}
int main(){
	pw[0]=1;for(int i(1);i<N;++i) pw[i]=(pw[i-1]<<1)%mod;
	scanf("%d",&T);
	while(T--){
		scanf("%d%d",&n,&q);
		for(int i(1);i<=n;++i) scanf("%d",&a[i]);
		for(int i(1);i<n;++i) a[i]^=a[i+1];
		for(int i(1);i<n;++i) Q[i].clear();
		for(int i(1);i<=q;++i){
			int op,l,r,x;
			scanf("%d%d%d%d",&op,&l,&r,&x);
			Q[r-1].push_back({op,l,x,i});
		}
		memset(b,0,sizeof(b));
		memset(p,0,sizeof(p));
		for(int r(1);r<n;++r){
			Insert(a[r],r);
			for(auto O:Q[r]){
				int l(O[1]),x(O[2]),id(O[3]);
				if(O[0]){
					for(int i(30);~i;--i)
						if(p[i]>=l&&(x^b[i])>x)
							x^=b[i];
					ans[id]=x;
				}
				else{
					int cur(0);LL ret(0);
					memset(sum,0,sizeof(sum));
					for(int i(0);i<=30;++i) sum[i]=(p[i]>=l);
					for(int i(1);i<=30;++i) sum[i]+=sum[i-1];
					for(int i(30);~i;--i){
						if(p[i]>=l){
							if(x>>i&1){
								ret+=(i?(1ll<<sum[i-1]):1);
								if(ret>=mod) ret-=mod;
								if(cur>>i&1^1) cur^=b[i];
							}
							else if(cur>>i&1) cur^=b[i];
						}
						else{
							if(x>>i&1){
								if(cur>>i&1^1){
									ret+=(i?(1ll<<sum[i-1]):1);
									if(ret>=mod) ret-=mod;
									break;
								}
							}
							else if(cur>>i&1) break;
						}
						if(!i) if((++ret)>=mod) ret-=mod;
					}
					ans[id]=pw[r-l+1-sum[30]]*ret%mod;
				}
			}
		}
		for(int i(1);i<=q;++i) printf("%d\n",ans[i]);
	}
	return 0;
}
```
