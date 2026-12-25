@[取名真难！](luogu://user/398047) 学长口胡了一个神秘做法简直对完了。

考虑它的限制相当于把每两位展开到三位使其不出现长为三的连续段，直接插空放，原数列两位加一个隔板。大概类似于 $\texttt{00110110}\rightarrow\texttt{00?11?01?10?}$。

你发现这种限制下只有两个状态放不了，分别是 $\texttt{00?11}$ 和 $\texttt{11?00}$。

你发现这种限制下只有两个状态 $\texttt 0$ 和 $\texttt 1$ 都能放，分别是 $\texttt{01?01}$ 和 $\texttt{10?10}$。发现剩下的两侧状态都是存在恰好一个方案的。

考虑拿 $\texttt{01101}$ 来表示 $\texttt{0011}$，$\texttt{01001}$ 表示 $\texttt{0101}$，$\texttt{10110}$ 表示 $\texttt{1100}$，$\texttt{10010}$ 表示 $\texttt{1010}$。如果奇数情况剩下单个字符直接接到末尾。

:::info[P18099]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define ir(i,a,b) for(int i=b;i>=a;i--)
#define db double
#define ld long double
#define YES cout<<"YES\n"
#define Yes cout<<"Yes\n"
#define NO cout<<"NO\n"
#define No cout<<"No\n"
#define re return
#define len(str) (str.length())
#define inr(L,R,l,r) (l<=L and R<=r)
#define ofr(L,R,l,r) (L>r or l>R)
#define lowbit(x) (x&(-x))
#define tn2 tuple<node*,node*>
#define tn3 tuple<node*,node*,node*>
#define mt make_tuple
#define np nullptr
#define ioo cin.tie(0)->sync_with_stdio(0);cout.tie(0)->sync_with_stdio(0);
#define popc __builtin_popcount
using namespace std;
const int maxn=1e6+114;
int s[maxn],a[maxn];

void solve1()
{
	int n;
	cin>>n;
	rep(i,1,n)
	{ 
		char c;
		cin>>c;
		s[i]=c-'0';
	}
	int m=0;
	rep(i,1,n)
	{
		a[++m]=s[i];
		if(i%2==0) m++,a[m]=0;;
	}
	a[m+1]=4;
	rep(i,6,m)
	{
		if(a[i-5]==a[i-4] and a[i-4]!=a[i-2] and a[i-2]==a[i-1])
		{
			if(a[i-5]==0)
			{
				a[i-5]=2;a[i-4]=3;a[i-3]=3;a[i-2]=2;a[i-1]=3;
			}else{
				a[i-5]=3;a[i-4]=2;a[i-3]=3;a[i-2]=3;a[i-1]=2;
			}
		}
		i+=2;
	}
	rep(i,3,m)
	{
		if(a[i]==0)
		{
			bool flag=0;
			flag|=a[i-2]%2==a[i-1]%2 and a[i-1]%2==0;
			if(i<m) flag|=a[i-1]%2==a[i+1]%2 and a[i+1]%2==0;
			if(i+1<m) flag|=a[i+2]%2==a[i+1]%2 and a[i+1]%2==0;
			if(flag==0) a[i]=0;
			else a[i]=1;
		}
		i+=2;
	}
	cout<<m<<endl;
	rep(i,1,m) cout<<a[i]%2;cout<<endl;
}
void solve2()
{
	int n;
	cin>>n;
	int m=0;
	rep(i,1,n)
	{
		char c;
		cin>>c;
		s[i]=c-'0';
		m+=i%3!=0;
	}
	cout<<m<<endl;
	rep(i,1,n)
	{
		if(i+5<=n)
		{
			if(s[i]==0 and s[i+1]==1 and s[i+2]==1 and s[i+3]==0 and s[i+4]==1)
			{
				cout<<"0011";i+=5;continue;
			}
			if(s[i]==1 and s[i+1]==0 and s[i+2]==1 and s[i+3]==1 and s[i+4]==0)
			{
				cout<<"1100";i+=5;continue;
			}
		}
		cout<<s[i];
		if(i+1<=n) cout<<s[i+1];
		i+=2;
	}
	cout<<endl;
}
int main()
{
	int T,r;
	cin>>T>>r;
	if(r==1)
	{
		while(T--)
		{
			solve1();
		}
	}else{
		while(T--)
		{
			solve2();
		}
	}
}
```
:::
