你将扮演一位名为“旅行者”的神秘角色，在自由的旅行中邂逅性格各异、能力独特的同伴们，和他们一起击败强敌，找回失散的亲人——同时，逐步发掘“原神”的真相。   
phy 都写了这道题，我不可能不写对吧。  
由于你的答案可以与标准答案有 $2 \times 10^4$ 的误差，而且 $n \le 10^{18}$，所以可以打表找规律。多打一点表可以得到 $ans=n \times 0.392072898145973$ 时可以通过本题。  
下面给出证明。  
正推较为困难，从反面思考。我们要求出每一个数不含平方因子的概率。因为是不含平方因子，所以没有 $2^2,3^2,\dots,p_k^2$ 这些的因子，所以不含平方因数的概率是 $\prod_{p}(1-\frac{1}{p^2})$。  
由著名的欧拉公式知 $\sum_{n}n^{-\delta}=\prod_{p}(1-p^{-\delta})^{-1}$，经简单计算知概率为 $\frac{1}{\sum_{i=1}^{\infty}\frac{1}{i^2}}=\frac{1}{\frac{\pi^2}{6}}=\frac{6}{\pi^2}$。  
所以答案所求即 $1-\frac{6}{\pi^2}$。
```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=b;i>=a;--i)
#define pv(i,p) for(int i=0;i<p.size();++i)
#define ptc putchar
#define il inline
#define reg register
// #define push_back pb
#define mp make_pair
#define eb emplace_back
// #define ret; return 0;
using namespace std;
const int N=100005;
const int MOD=998244353;
const int INF=0x3f3f3f3f;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
int Max(int a,int b){return a>b?a:b;}
int MAX(int a,int b,int c){return Max(a,Max(b,c));}
int Min(int a,int b){return a<b?a:b;}
int MIN(int a,int b,int c){return Min(a,Min(b,c));}
void Swap(int&a,int&b){int tmp=a;a=b;b=tmp;}
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<3)+(x<<1)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
int t;
void solve(){
	cin>>t;
	while(t--){
		int x;cin>>x;
		cout<<(int)(x*1.0*0.39207289814597)<<'\n';
	}
}
signed main(){
	// freopen(,,stdin);
	// freopen(,,stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	solve();
	return 0;
}
```  
后记：有一个朋友告诉我，把 $\pi$ 的后几位换成 $114514$ 变成 $3.141592653589793114514$ 也能过。
