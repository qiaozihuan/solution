首先，我们按照括号序列的经典做法将 `(` 视为 $1$， `)` 视为 $-1$。

那么括号序列合法的条件就是：任意前缀都 $\ge 0$。

这道题一看就是个动态规划，所以定义 $f_{i,j}$ 为考虑了前 $i$ 个字符串，按照上面做法的和为 $j$ 的最大长度，考虑字符串 $k$ 能加入的条件就是：字符串 $k$ 最小前缀 $mn+j \ge 0$。

所以转移非常自然在 $mn+j \ge 0$ 条件下有 $f_{i-1,j} + |S_i| \to f_{i,j+res} $ 其中 $res$ 是字符串 $i$ 的按照上面方式计算的整串值，$|S_i|$ 为字符串 $i$ 的长度。

但是要是你直接这样子写跑 $01$ 背包，你就会发现连样例一都过不了，聪明的你想了一下发现样例一错误的原因是第一个串上来 $mn=-1 <0$ 但实际上我们可以先放 $mn \ge 0$ 的串来转移，为了让后面的能转移，我们将字符串 $res \ge 0$ 的按照 $mn$ 递减排序，$res <0$ 的也按照 $mn$ 递减排序然后跑 $01$ 背包。

这样排序的意义就是 $res \ge 0$ 的可以放在最左边让答案串的 $res$ 升高，从而拼上更多 $res <0$ 的串。

实际上代码为了避免负下标选择将整个 $res <0$ 的串取反即 $mn-res \to mn,-res \to res$。排序后跑两次 $01$ 背包，统计答案时候枚举答案串 $res$ 大小，然后 $f_{res}+f1_{res} \to ans$ 就做完了，精细实现一下轻松最优解。

还有不懂的可以看一下代码：

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define ll long long
#define FOR(i,a,b) for(int i=(a);i<=(int)b;i++)
#define ROF(i,a,b) for(int i=(b);i>=(int)a;i--)
const int N=310,M=N*N;
const ll inf=1e18+10;
const ll mod=1e9+7;
const double eps=1e-7;
using Vl=vector<int>;
using PI=array<ll,2>;
int n,f[M],f1[M];
string s[N];
inline void ckmx(int &x,int y){x=max(x,y);}
struct node{
	int len,mn,res;
	inline bool operator<(const node& b)const{return mn^b.mn?mn>b.mn:len>b.len;}
};
vector<node> v1,v2;
int main(){
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;int Ct=0,Ct1=0;
	FOR(i,1,n){
		cin>>s[i];int mn=mod,res=0;
		for(char c:s[i]) mn=min(mn,res+=(c=='('?1:-1));
		if(res<0) v2.push_back({(int)s[i].size(),mn-res,-res}),Ct1-=res;
		else v1.push_back({(int)s[i].size(),mn,res}),Ct+=res;
	}
	sort(v1.begin(),v1.end());sort(v2.begin(),v2.end());
	fill(f+1,f+Ct+1,-mod),fill(f1+1,f1+Ct1+1,-mod);
	int pre=0;
	for(auto _:v1){
		int len=_.len,mn=_.mn,res=_.res;
		ROF(j,max(0,-mn),pre) if(f[j]!=-mod) ckmx(f[j+res],f[j]+len);
		pre+=res;
	}
	int pre1=0;
	for(auto _:v2){
		int len=_.len,mn=_.mn,res=_.res;
		ROF(j,max(0,-mn),pre1) if(f1[j]!=-mod) ckmx(f1[j+res],f1[j]+len);
		pre1+=res;
	}
	pre=min(pre,pre1);int ans=0;
	FOR(i,0,pre) if(f[i]!=-mod&&f1[i]!=-mod) ans=max(ans,f[i]+f1[i]);
	cout<<ans;
    return 0;
}
```

::::
