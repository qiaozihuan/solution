暴力过了？

暴力过了！

考虑暴力，枚举左上角位置 $(i,j)$，然后这两个子矩阵是否满足条件，如果满足条件，就加入答案。

时间复杂度看起来是 $O(n^4)$，但是其实根本跑不满，加上超大时限，所以暴力过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
namespace florr{
	#ifdef __linux__
	#define gc getchar_unlocked
	#define pc putchar_unlocked
	#else
	#define gc _getchar_nolock
	#define pc _putchar_nolock
	#endif
    #define meow ios_base::sync_with_stdio(false);cin.tie(0)
	#define rep(i,l,r,k) for(int i=l;i<=r;i+=k)
	#define rrep(i,r,l,k) for(int i=r;i>=l;i-=k)
	#define loop(i,st,ed,nxt) for(int i=st;i!=ed;i=nxt)
	#define file(s) freopen(s".in","r",stdin),freopen(s".out","w",stdout);
	const int inf=0x3f3f3f3f;
	const long long infll=0x3f3f3f3f3f3f3f3fll;
	const __int128 infi128=(__int128(1)<<126);
	mt19937 __rnd(time(0));
	template<typename T=int>T rd()
	{
		T x=0;bool w=0;
		char ch=gc();
		for(;!isdigit(ch);ch=gc())w|=(ch=='-');
		for(;isdigit(ch);ch=gc())x=(x<<3)+(x<<1)+(ch^48);
		return w?-x:x;
	}
	template<typename T=int>void wt(T x)
	{
		if(x<0)pc('-'),x=-x;
		if(x>9)wt(x/10);
		pc(x%10+48);
	}
	__int128 abs(__int128 x){return x<0?-x:x;}
	int rnd(int l,int r){return abs((int)(__rnd()))%(r-l+1)+l;}
	string rdstr(string charSet)
	{
		bool mp[256];
		memset(mp,0,sizeof mp);
		for(auto chars:charSet)mp[chars]=1;
		string s;
		char ch=gc();
		for(;ch!=EOF&&!mp[ch];ch=gc());
		for(;mp[ch];ch=gc())s+=ch;
		return s;
	}
	void wtstr(string s,int l,int r){rep(i,l,r,1)pc(s[i]);}
	template<typename T,int N>struct Fenwick
	{
		T tr[N+5];
		void add(int x,int v){rep(i,x,N,i&-i)tr[i]+=v;}
		int qry(int x){return x<=0?0:tr[x]+qry(x-(x&-x));}
	};
	template<typename T,int MAX>struct matrix
	{
		T a[MAX][MAX];
		int n,m,mod;
		matrix(int _n=0,int _m=0){n=_n,m=_m,memset(a,0,sizeof a);}
		void clr(){memset(a,0,sizeof a);}
		int* operator[](const int&x){return a[x];}
	};
}//namespace florr
using namespace florr;
constexpr int N=505;
int a[N][N],b[N][N];
vector<pair<int,int> >ans;
int match(int i,int j,const vector<pair<int,int> >&vec)
{
	for(const auto &[x,y]:vec)
		if(a[x][y]!=b[x+i-1][y+j-1])return 0;
	return 1;
}
void solve()
{
	vector<pair<int,int> >vec;
	int n1,m1;
	cin>>n1>>m1;
	rep(i,1,n1,1)rep(j,1,m1,1)
	{
		cin>>a[i][j];
		if(a[i][j])vec.emplace_back(i,j);
	}
	int n2,m2;
	cin>>n2>>m2;
	rep(i,1,n2,1)rep(j,1,m2,1)cin>>b[i][j];
	rep(i,1,n2-n1+1,1)rep(j,1,m2-m1+1,1)
		if(match(i,j,vec))ans.emplace_back(i,j);
	cout<<ans.size()<<'\n';
	sort(ans.begin(),ans.end());
	for(const auto&[x,y]:ans)
		cout<<x<<' '<<y<<'\n';
}
signed main()
{
//	file("");
	meow;
	signed T=1;
	//cin>>T;
	//T=rd<signed>();
	rep(i,1,T,1)solve();
}
/*
1. freopen 开了吗？
2. long long 开了吗
3. 数组开的够大吗
4. 对拍过了吗
5. 极限数据测了吗
*/
```
