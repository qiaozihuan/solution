纪念让我 rating -100 的这道题。


#### 思路分析

我们先将原图画上来，对于每个 $i$，将其与它的后继 $p_i$ 连边，容易发现它会形成若干个基环树。

考虑再将 $i$ 与给的 $a_i$ 连边，它也会形成若干个基环树，可以将原图和新图非环的部分扔掉，因为这一定可以被满足，将新图一个长度为 $y$ 的环给拍在原图一个长度为 $x$ 的环，容易发现它需满足的条件为 $\frac{x}{\gcd(x,n+k)}=y$，且会形成 $\gcd(x,n+k)$ 个长度为 $y$ 的环。


将新图中每个长度的环的数量记下来，记为 $c_i$，然后枚举 $x$，将 $\gcd(x,n+k)$ 放入 $\frac{x}{\gcd(x,n+k)}$ 中做完全背包看是否能凑出 $c_i$，可以有 $40$ 分。

考虑优化，这个背包的思路肯定不能沿用，进一步地，考虑新图中长度为 $y$ 的环能用几个凑成原图中的环，设其为 $q$，即上文所述的  $\gcd(x,n+k)$，发现当 $y$ 与 $\frac{n+k}{q}$ 互素时满足条件，容易得到当 $y$ 一定时，所有满足条件的 $q$ 都是 $q_{\min}$ 的倍数，直接唯一分解即可证明。

这样就好写了，还是枚举 $x$，将 $\gcd(x,n+k)$ 放入 $\frac{x}{\gcd(x,n+k)}$ 中，但判断时直接将第 $i$ 组中的最小值拎出来看 $c_i$ 是不是它的倍数即可。

时间复杂度 $\mathcal{O}(n \log n)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=5e5+10;
const int inf=1e9;
inline int read(){
	int x=0;
	bool flag=1;
	char c=getchar_unlocked();
	while(c<'0'||c>'9'){
		if(c=='-')
			flag=0;
		c=getchar_unlocked();
	}
	while(c>='0'&&c<='9'){
		x=(x<<1)+(x<<3)+c-'0';
		c=getchar_unlocked();
	}
	return (flag?x:~(x-1));
}

inline void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
    return;
}
int T,n,k;
int a[N];
int mn[N];
int sum[N];
int S[N];
int top;
int res;
int cnt=0;
bool instack[N];
bool is[N];
int low[N],dfn[N];
inline int gcd(int a,int b){
	return b==0?a:gcd(b,a%b);
}
inline void tarjan(int u){
	cnt++;
	top++;
	S[top]=u;
	dfn[u]=low[u]=cnt;
	instack[u]=1;
	if (!dfn[a[u]]){
		tarjan(a[u]);
		low[u]=min(low[u],low[a[u]]);
	}
	if (instack[a[u]]) low[u]=min(low[u],low[a[u]]);
	if (low[u]==dfn[u]){
		instack[u]=0;
		res=0;
		while (S[top]!=u){
			res++;
			instack[S[top]]=0;
			is[S[top]]=1;
			top--;
		}
		top--;
		res++;
		if (res>1 || a[u]==u){
			is[u]=1;
			sum[res]++;	
		}
	} 
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
//	cin>>T;
	T=read();
	while (T--){
//		cin>>n>>k;
		n=read();k=read();
		cnt=top=0;
		F(i,1,n){
			//cin>>a[i];
			a[i]=read(); 
		}
		F(i,1,n) low[i]=dfn[i]=instack[i]=sum[i]=is[i]=0;
		F(i,1,n) if (!dfn[i]) tarjan(i);
		bool p=1;
		F(i,1,n){
			if (!is[a[i]]){
				p=0;
				break;
			}
		}
		F(i,1,n) mn[i]=inf;
		if (p){
			int q;
			F(i,1,n){
				q=gcd(i,n+k);
				mn[i/q]=min(mn[i/q],q);
			}
			F(i,1,n){
				if (sum[i]%mn[i]!=0){
					p=0;
					break;
				}
			} 
		}
		cout<<((p)?"Yes\n":"No\n");
	}
	return 0;
}
```
