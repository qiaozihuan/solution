考虑原问题怎么做：

设 $dp(i,j)$ 表示考虑 $1\sim i$ 并在 $i$ 处填了 $j$ 的总合法方案数。考虑每次用合法的方案数容斥掉不合法的方案，而 $a_{i-len+1}\sim a_i$ 都为 $j$ 或者 $-1$ 时 $dp(i,j)$ 直接转移才会记录不合法的方案。记这个条件为 $*_{i,j}$ 于是有：
$$
\left\{\begin{matrix} dp(i,j)=0, & a_i \neq -1,a_i\neq j
 \\dp(i,j)=\sum_k dp(i-1,k)-\sum_k dp(i-len,k)+dp(i-len,j), & *_{i,j}
\end{matrix}\right.
$$
如果不是上述情况则 $dp(i,j)=\sum_k dp(i-1,k)$。这样做是 $O(nk)$ 的，可以通过原问题。

观察这个式子，固定 $i$，对于每一项非零 $j$ 都有恒定贡献项 $\sum_k dp(i-1,k)$，只有对于 $a_i\neq -1$ 的项在 $j=a_i$ 处值与其余 $j$ 不同。而对于 $a_i = -1$ 的项，其值的相等情况和 $i-len$ 是相同的。这也就说明，对于同一个 $i$，$dp(i,j)$ 的值最多只有两种。于是我们维护这两种值即可做到 $O(n\log n)$，其中 log 来自判断条件是否成立需要的 multiset。

```c++
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define i28 __int128 
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fir first
#define INF (1e15) 
#define sec second
#define pb push_back
#define eb emplace_back

const int N=2e6+9,M=100+9;
const int MOD=1e9+7;
const double eps=1e-9;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret; 
}

#define int long long
int n,len,k,a[N],f[N][3],g[N];
multiset<int> s;
void Mian(int TestCase){
	cin>>n>>k>>len;
	for(int i=1;i<=n;++i) cin>>a[i];
	for(int i=0;i<=n;++i) g[i]=-1; f[0][0]=1; 
	for(int i=1;i<=n;++i){
		if(a[i]!=-1) s.insert(a[i]); 
		if(i>len && a[i-len]!=-1) s.erase(s.lower_bound(a[i-len]));
		if(a[i]==-1){
			f[i][1]=f[i-1][0];
			if(i>=len && s.empty()){
				if(g[i-len]==-1)
					f[i][1]=(f[i][1]-f[i-len][0]+f[i-len][1]+MOD)%MOD;
				else{
					g[i]=g[i-len]; 
					f[i][1]=(f[i-1][0]-f[i-len][0]+f[i-len][1]+MOD)%MOD;
					if(g[i]!=-1) f[i][2]=(f[i-1][0]-f[i-len][0]+f[i-len][2]+MOD)%MOD;	
				}
			}else if(i>=len && *s.begin()==*s.rbegin()){
				g[i]=*s.begin();
				int val=(g[i-len]==g[i]?f[i-len][2]:f[i-len][1]);
				f[i][2]=(f[i-1][0]-f[i-len][0]+val+MOD)%MOD;
			}
		}else{
			g[i]=a[i];
			f[i][1]=0; f[i][2]=f[i-1][0]; 
			if(i>=len && *s.begin()==*s.rbegin()){
				int val=(g[i-len]==g[i]?f[i-len][2]:f[i-len][1]);
				f[i][2]=(f[i-1][0]-f[i-len][0]+val+MOD)%MOD;
			}
		}
		f[i][0]=(f[i][1]*(k-1)%MOD+((g[i]==-1)?f[i][1]:f[i][2]))%MOD;
	//	cout<<i<<' '<<g[i]<<' '<<f[i][0]<<' '<<f[i][1]<<' '<<f[i][2]<<endl; 
	}
	cout<<f[n][0];
}
void Mianclr(){
	
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);     
	
	//freopen("grid.in","r",stdin);
	//freopen("grid.out","w",stdout);
	
    int c=0,T=1; //cin>>c>>T;
    while(T--){
		Mian(c);
		Mianclr();
	}
}
``
