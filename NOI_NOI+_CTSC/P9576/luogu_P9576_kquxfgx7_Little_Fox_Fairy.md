题意是要求你选 $ s $ 不相交的一段前缀与一段后缀，查询拼起来后的串有多少个 $ t $ 作为子串。

首先当 $ t $ 在前缀和后缀中的情况是显然的，直接枚举左端点算答案即可。

现在来考虑 $ t $ 是前后缀拼出来的情况的答案。

最暴力的，你可以枚举 $ t $ 的断点 $ p $，令 $ t_{1,p} $ 放在前缀的子串中，令 $ t_{p+1,|t|} $ 放在后缀的子串中。

对于 $ t_{1,p} $ 和 $ t_{p+1,|t|} $，我们分别求出它们在原串的中匹配的位置集合 $ A $ 与 $ B $。

那么此时的答案即为 $ \sum\limits_{i \in A,j \in B} [j-i \ge |t|] $。

此时要枚举断点并进行匹配，复杂度大概是 $ O(n^3) $ 级别的，无法接受。

考虑不枚举断点，先预处理出 $ s $ 每个后缀与 $ t $ 的 LCP 数组 $ a $ 以及 $ s $ 的每个前缀与 $ t $ 的 LCS 数组 $ b $。

然后枚举前缀与后缀的端点 $ i,j $，那么 $ i,j $ 有贡献，当且仅当：

$$
\begin{cases}
j-i \ge |t| \\ 
a_i + b_j \ge |t|
\end{cases}
$$

此时的贡献是 $ a_i + b_j - |t| + 1 $。

后面就是套路了，给不等式组移项。

$$
\begin{cases}
i \le j - |t| \\ 
a_i \ge |t| - b_j
\end{cases}
$$

二维偏序问题，随便做。

### Code:

```cpp
#include<bits/stdc++.h>
#define int long long 
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO
} using namespace fast_IO;
typedef unsigned long long ull;
const int N=4e5+10;
const ull p=13331;

int n,m,a[N],b[N];
ull fac[N],hs1[N],hs2[N];
string s,t;
vector<int> e[N];
inline ull query1(int l,int r) {
	return hs1[r]-hs1[l-1]*fac[r-l+1];
}
inline ull query2(int l,int r) {
	return hs2[r]-hs2[l-1]*fac[r-l+1];
}
inline bool check1(int p,int len) {
	if (p+len-1>n) return 0;
	return (query1(p,p+len-1)==query2(1,len));
}
inline bool check2(int p,int len) {
	if (p-len+1<1) return 0;
	return (query1(p-len+1,p)==query2(m-len+1,m));
}
void init() {
	const int up=max(n,m);
	fac[0]=1;rep(i,1,up) fac[i]=fac[i-1]*p;
	rep(i,1,n) hs1[i]=hs1[i-1]*p+s[i];
	rep(i,1,m) hs2[i]=hs2[i-1]*p+t[i];
	rep(i,1,n) {
		int L=0,R=m,res=0;
		while (L<=R) {
			int mid=L+R>>1;
			if (check1(i,mid)) L=mid+1,res=mid;
			else R=mid-1;
		}
		a[i]=res;
		L=0,R=m;
		while (L<=R) {
			int mid=L+R>>1;
			if (check2(i,mid)) L=mid+1,res=mid;
			else R=mid-1;
		}
		b[i]=res;
	}
	return ;
}
struct BIT {
	int t[N];
	#define lowbit(x) (x&-x)
	void upd(int x,int val) {
		x++;
		while (x<=n) {
			t[x]+=val;
			x+=lowbit(x);
		}
		return ;
	}
	int query(int x) {
		x++;
		int res=0;
		while (x) {
			res+=t[x];
			x-=lowbit(x);
		}
		return res;
	}
}t1,t2;
signed main() {
    cin>>s;cin>>t;
    n=s.size(),m=t.size();
    s=" "+s,t=" "+t;
	init();
	int res=0;
	rep(i,1,n) if (b[i]==m) res+=((i-m)*(i-m+1)/2+(n-i)*(n-i+1)/2);
	rep(i,m+1,n) {
		t1.upd(m-a[i-m],1),t2.upd(m-a[i-m],a[i-m]);
		res+=t2.query(b[i])+(b[i]-m+1)*t1.query(b[i]);
        if (b[i]==m) res-=t1.query(b[i]);
        res-=t1.query(0);
	}
	cout<<res<<endl;
	return (0-0);
}
```
