:::::info[闲话]
一定程度上参考了官解和原有题解。
:::::
:::::success[Hint 1]
考虑 $\Theta(n^2)$ 做法，考虑到我们不可能对 $2$ 的幂次求最大值，考虑观察性质。
:::::
:::::success[Hint 2]
由于 Max-Add 卷积一般多项式次数最优只能为 $2$，所以我们不妨尝试能否除以 $w$ 之类的东西，尝试 bitset。
:::::
#### 对应 Hint 1：  
我们考虑观察性质，因为我们发现我们不可能直接对 $2$ 的幂次求最大值。我们发现由于本题是选择两个数加和，那么由于 $x,y,z\in Z,x>y,z\Rightarrow 2^x\ge 2^y+2^z$，那么我们最大化答案等价于最大化二元组 $(\max(a_j,b_k),\min(a_j,b_k))$，那么我们直接枚举 $j,k$ 即可做到 $\Theta(n^2)$。  
#### 对应 Hint 2：  
众所周知 Max-Add 卷积一般多项式次数只能做到 $2$，所以我们不妨尝试一些比如说 bitset 之类的东西，我们尝试往上面靠。  

我们首先考虑能否得到一个比较好上手的求答案顺序，我们首先发现 $[0,n-1]$ 和 $[n-1,2n-2]$ 的答案求法是完全对称的，我们可以首先考虑一边，比如 $[0,n-1]$。  

我们发现对于位置 $i$，我们只需要考虑 $a_0,a_1\cdots,a_i$ 和 $b_0,b_1,\cdots,b_i$，同时我们又发现我们的 $\max(a_j,b_k)$ 一定能取到这些数的最大值，那么我们不妨考虑所有是 $\max(a_i,b_i)$ 的前缀最大值的位置。  

设这个位置是 $l$，下一个位置的前面一个位置是 $r$，那么 $[l,r]$ 之间的所有答案都必须取到 $\max(a_l,b_l)$，我们发现 $l$ 前面不可能有这个最大值，那么我们容易发现最优解一定是一个下标属于 $[l,r]$ 的拼上一个下标属于 $[0,r-l]$ 的数。  

我们将所有的 $[0,r-l]$ 上的 $a_i$ 和 $b_i$ 都丢进去一个数组里排个序（按数组的值降序排序），然后我们维护三个 bitset 分别用来表示有哪些位置还没有得到答案和两个序列各有哪些位置取到这个最大值，然后我们可以通过 bitset 的位运算来做到这一点，这个的维护是比较简单的，细节参见代码。  

这样我们就做完了这道题。  
时间复杂度为 $\Theta(\frac{n^2}{w})$，空间复杂度为 $\Theta(n)$。  

:::::success[code]
```cpp
#include<bits/stdc++.h>
#define inl inline
#define int long long
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e16
#define pb push_back
#define pob pop_back
#define pf push_front
#define pof pop_front 
#define fi first
#define se second
#define lcm(x,y) x/__gcd(x,y)*y
#define ull unsigned long long
#define prr make_pair
#define pii pair<int,int> 
#define gt(s) getline(cin,s)
#define at(x,y) for(const auto &x:y)
#define ff fflush(stdout)
#define mt(x,y) memset(x,y,sizeof(x))
#define idg isdigit
#define fp(s) string ssss=s;freopen((ssss+".in").c_str(),"r",stdin);freopen((ssss+\
".out").c_str(),"w",stdout);
#define sstr stringstream 
#define all(x) x.begin(),x.end()
#define mcy(a,b) memcpy(a,b,sizeof(b))
#define ui unsigned
#define si signed
#define eb emplace_back
#define pff(x) ((x)*(x))
#define eush emplace
#define double long double
#define pdi pair<double,int>
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
#ifdef __unix__
#define pc putchar_unlocked
#else
#define pc _putchar_nolock
#endif
using namespace std;
const int N=1e5+5,MOD=998244353;
int a[N],b[N],mx[N],pw[N<<1],n;
struct node{
	int idx,val,op;
	inl node(){
		idx=val=op=0;
	}
	inl node(int idx,int val,int op):idx(idx),val(val),op(op){}
};
inl int addm(int a){
	if(a>=MOD) return a-MOD;
	return a;
}
inl vector<int> solve(){
	vector<int>ans;
	ans.resize(N);
	mx[0]=max(a[0],b[0]);
	rep(i,1,n-1) mx[i]=max({mx[i-1],a[i],b[i]});
	rep(l,0,n-1){
		int r=l;
		while(r<n-1&&mx[r+1]==mx[r]) ++r;
        int len=r-l+1;
        bitset<N>x,y,vis;
        rep(i,l,r){
            vis[i]=1;
            if(a[i]==mx[l]) x[i]=1;
            if(b[i]==mx[l]) y[i]=1;
        }
        vector<node>g;
        rep(i,0,len-1) g.eb(i,a[i],0);
        rep(i,0,len-1) g.eb(i,b[i],1);
        sort(all(g),[&](node x,node y){
        	return x.val>y.val;
		});
        at(p,g){
        	int idx=p.idx,val=p.val,op=p.op;
//        	cout<<idx<<' '<<val<<' '<<op<<endl;
            if(!op){
                auto d=vis&(y<<idx);
                while(d!=0){
                    int x=d._Find_first();
                    vis[x]=d[x]=0;
                    ans[x]=pw[val];
//                  cout<<x<<endl;
                }
            }else{
                auto d=vis&(x<<idx);
                while(d!=0){
                    int x=d._Find_first();
                    vis[x]=d[x]=0;
                    ans[x]=pw[val];
//                  cout<<x<<endl;
                }
            }
        }
        l=r;
	}
//	rep(i,0,n-1) cout<<ans[i]<<' ';
//	cout<<endl; 
	rep(i,0,n-1) ans[i]=addm(ans[i]+pw[mx[i]]);
	return ans;
}
signed main(){
	fst;
	cin>>n;
	pw[0]=1;
	rep(i,1,2e5) pw[i]=addm(pw[i-1]<<1);
	rep(i,0,n-1) cin>>a[i];
	rep(i,0,n-1) cin>>b[i];
	vector<int>ans=solve();
	reverse(a,a+n);
	reverse(b,b+n);
	vector<int>ans2=solve();
	rep(i,0,n-1<<1)
		if(i<n) cout<<ans[i]<<' ';
		else cout<<ans2[(n-1<<1)-i]<<' ';
	return 'T'^'0'^'m'^'l'^'e';
}
```
:::::
