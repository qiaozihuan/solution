首先我们发现，当我们把所有方块推到一个角落之后，无论我们接下来怎么操作，对于每个角落来说方块的轮廓都是不会变化的。

然后我们考虑操作实际上只剩下两种：

1. 从某个角落出发绕一个环，由于轮廓不变，那么实际上每个点会替换成另一个点，最终将构成一个置换。
2. 从某个角落出发绕不出一个环，由于操作可逆（一次 $op$ 和一次 $op^{-1}$ 会抵消掉），所以我们实际上只有 $\mathcal O(1)$ 种情况，~~不过实际上还是有几十种~~。

先考虑绕环。可以发现，如果我们从一个角落开始绕环，那么我们永远绕的都是同一种环。因为顺时针和逆时针环是逆运算，同时用两个可以抵消，所以最后只剩下一种绕环方式。

在此基础上，于是所有的移动方案都可以看成先推到一个角落，用 2) 推到另一个角落，然后经过若干**相同的** 1) 的环。由于用 2) 的推法只有 $\mathcal O(1)$ 种，我们可以暴力环之前的移动方式，然后只需考虑能否通过固定的一些置换环从一个局面抵达另一个局面。

我们抽出所有置换环，那么实际上它上面发生的事情是一个循环移位，而我们希望通过循环移位让字符串匹配起来。排除不可能匹配的情况是无解之后，由 WPL 推论我们知道，所有整周期都是最小整周期的倍数，据此所有可能的移位步数模最小整周期都是同余的。使用 KMP 做字符串匹配并求出最小整周期即可。

接下来我们考虑判定同余方程组是否有解。如果我们直接用 exCRT 硬做会因为解太大爆掉，但我们可以沿用它的思路——我们判定两两同余方程是否都有解。事实上，这是充要的。

> Proof.  
> 必要性显然。  
> 充分性考虑 exCRT 的合并过程，我们归纳它。假设前 $k$ 个方程合成了一个同余方程 $x\equiv b\pmod M$，其中 $M=\operatorname{lcm}(m_1,m_2,\dots,m_k)$，现在我们考虑把方程 $k+1$ 合并进来，那么我们要求 $b\equiv a_{k+1}\pmod {\gcd(M,m_{k+1})}$，下面我们证明这可以被两两有解推出：  
> > 显然，对任意 $i\le k$，我们必然有 $a_i\equiv b\pmod {m_i}$。这显然可以推出 $a_i\equiv b\pmod {\gcd(m_i,m_{k+1})}$。  
> > 又因两两有解，我们有 $a_i\equiv a_{k+1}\pmod {\gcd(m_i,m_{k+1})}$。两者结合我们有 $a_{k+1}\equiv b\pmod {\gcd(m_i,m_{k+1})}$。  
> > 这样实际上我们得到了 $k$ 个方程。我们考虑合并这 $k$ 个方程，结果显然是 $b\equiv a_{k+1}\pmod{\operatorname{lcm}(\gcd(m_i,m_{k+1}))}$。实际上我们可以证明，$\operatorname{lcm}(\gcd(m_i,m_{k+1}))=\gcd(M,m_{k+1})$，对每个质因子考虑即可，结论很显然。

考虑到所有置换环长度之和为 $\mathcal O(nm)$，而长度相同的置换环一定只保留一个，所以我们实际上只有 $\mathcal O(\sqrt{nm})$ 个同余方程，暴力两两枚举判断即可。

总时间复杂度 $\mathcal O(Cnm\log V)$，其中 $C$ 是一个巨大的常数，表示环之前部分的移动方式数量。我的代码里 $C=64$，不过显然跑不满。

写的时候注意复杂度，同余方程组和置换环都容易大意写假。

```cpp
#include <bits/stdc++.h>
#define ET return 0
#define fi first
#define se second
#define mp make_pair
#define pb emplace_back
#define ll long long
#define ull unsigned long long
#define inf INT_MAX
#define uinf INT_MIN
#define pii pair<int,int>
#define pll pair<ll,ll>
#define fr1(i,a,b) for(int i=a;i<=b;i++)
#define fr2(i,a,b) for(int i=a;i>=b;i--)
#define ld long double
#define il inline
#define all(a) a.begin(),a.end()
using namespace std;
const int N=2.5e5+10;
#define matrix vector<vector<int>>
int n,m;
matrix a,b;
matrix Move(matrix x,int op){
	if(op==0){
		fr1(i,1,n){
			int poi=1;
			fr1(j,1,m){
				while(poi<=m&&x[i][poi]==0) poi++;
				if(poi==m+1) x[i][j]=0;
				else x[i][j]=x[i][poi],poi++;
			}
		}
		return x;
	}
	if(op==1){
		fr1(i,1,n){
			int poi=m;
			fr2(j,m,1){
				while(poi>=1&&x[i][poi]==0) poi--;
				if(poi==0) x[i][j]=0;
				else x[i][j]=x[i][poi],poi--;
			}
		}
		return x;
	}
	if(op==2){
		fr1(j,1,m){
			int poi=1;
			fr1(i,1,n){
				while(poi<=n&&x[poi][j]==0) poi++;
				if(poi==n+1) x[i][j]=0;
				else x[i][j]=x[poi][j],poi++;
			}
		}
		return x;
	}
	if(op==3){
		fr1(j,1,m){
			int poi=n;
			fr2(i,n,1){
				while(poi>=1&&x[poi][j]==0) poi--;
				if(poi==0) x[i][j]=0;
				else x[i][j]=x[poi][j],poi--;
			}
		}
		return x;
	}
}
#define ID(x,y) (x-1)*m+y
int pm[N];
bool vis[N];
int s[N],t[N];
int bol[N];
int kmp[N<<1];
int match(vector <int> S,vector <int> t){
	S.insert(S.begin(),'@');
	vector <int> T;
	T.pb('@');
	for(auto i:t) T.pb(i);
	for(auto i:t) T.pb(i);
	int j=0;
	fr1(i,2,S.size()-1){
		while(j&&S[j+1]!=S[i]) j=kmp[j];
		if(S[j+1]==S[i]) j++;
		kmp[i]=j;
	}
	j=0;
	fr1(i,1,T.size()-1){
		while(j&&S[j+1]!=T[i]) j=kmp[j];
		if(S[j+1]==T[i]) j++;
		if(j==S.size()-1) return i-(S.size()-1);
	}
	return -1;
}
int getperiod(vector <int> T){
	T.insert(T.begin(),'@');
	int j=0;
	fr1(i,2,T.size()-1){
		while(j&&T[j+1]!=T[i]) j=kmp[j];
		if(T[j+1]==T[i]) j++;
		kmp[i]=j;
	}
	while(j){
		if((T.size()-1)%(T.size()-1-j)==0) return T.size()-1-j;
		j=kmp[j];
	}
	return T.size()-1;
}
bool Consider(matrix a,matrix b,vector <int> opt){
	fr1(i,1,n){
		fr1(j,1,m) if((a[i][j]==0)^(b[i][j]==0)) return 0;
	}
	vector <pii> equ;
	fr1(i,1,n*m) bol[i]=0;
	fr1(i,1,n*m) pm[i]=vis[i]=0;
	fr1(i,1,n) fr1(j,1,m) s[ID(i,j)]=a[i][j],t[ID(i,j)]=b[i][j];
	matrix id(n+1);
	fr1(i,1,n){
		id[i].resize(m+1);
		fr1(j,1,m){
			if(a[i][j]) id[i][j]=ID(i,j);
		}
	}
	for(auto i:opt) id=Move(id,i);
	fr1(i,1,n){
		fr1(j,1,m){
			if(a[i][j]) pm[ID(i,j)]=id[i][j];
		}
	}
	fr1(i,1,n*m){
		if(!pm[i]||vis[i]) continue;
		vector <int> S,T;
		int now=i;
		do{
			S.pb(s[now]),T.pb(t[now]);
			vis[now]=1;
			now=pm[now];
		}while(now!=i);
		int pass=match(S,T);
		if(!(~pass)) return 0;
		int period=getperiod(T);
		pass%=period;
		if(bol[period]){
			if(pass+1!=bol[period]) return 0;
		}
		else{
			bol[period]=pass+1;
			equ.pb(mp(period,pass));
		}
	}
	for(auto i:equ){
		for(auto j:equ){
			if((i.se-j.se)%__gcd(i.fi,j.fi)!=0) return 0;
		}
	}
	return 1;
}
bool consider(matrix a,matrix b,vector <int> opt){
	bool flg=0;
	fr1(i,0,3){
		flg|=Consider(a,b,opt);
		int x=opt[0];
		opt.erase(opt.begin());
		opt.pb(x);
		a=Move(a,x);
	}
	return flg;
}
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>n>>m;
	a.resize(n+1); b.resize(n+1);
	fr1(i,1,n){
		a[i].resize(m+1);
		fr1(j,1,m){
			char c;
			cin>>c;
			if(c=='.') a[i][j]=0;
			else a[i][j]=c-'a'+1;
		}
	}
	fr1(i,1,n){
		b[i].resize(m+1);
		fr1(j,1,m){
			char c;
			cin>>c;
			if(c=='.') b[i][j]=0;
			else b[i][j]=c-'a'+1;
		}
	}
	bool flg=0;
	{
		bool sub=1;
		fr1(i,1,n) fr1(j,1,m) sub&=(a[i][j]==b[i][j]);
		flg|=sub;
	}
	{
		fr1(k,0,3){
			matrix na=Move(a,k);
			bool sub=1;
			fr1(i,1,n) fr1(j,1,m) sub&=(na[i][j]==b[i][j]);
			flg|=sub;
		}
	}
	{
	matrix na=Move(Move(a,1),2);
	flg|=consider(na,b,{0,3,1,2});
	flg|=consider(na,b,{3,0,2,1});
	}
	{
	matrix na=Move(Move(a,2),1);
	flg|=consider(na,b,{0,3,1,2});
	flg|=consider(na,b,{3,0,2,1});
	}
	{
	matrix na=Move(Move(a,3),1);
	flg|=consider(na,b,{0,2,1,3});
	flg|=consider(na,b,{2,0,3,1});
	}
	{
	matrix na=Move(Move(a,1),3);
	flg|=consider(na,b,{0,2,1,3});
	flg|=consider(na,b,{2,0,3,1});
	}
	{
	matrix na=Move(Move(a,3),0);
	flg|=consider(na,b,{2,1,3,0});
	flg|=consider(na,b,{1,2,0,3});
	}
	{
	matrix na=Move(Move(a,0),3);
	flg|=consider(na,b,{2,1,3,0});
	flg|=consider(na,b,{1,2,0,3});
	}
	{
	matrix na=Move(Move(a,0),2);
	flg|=consider(na,b,{1,3,0,2});
	flg|=consider(na,b,{3,1,2,0});
	}
	{
	matrix na=Move(Move(a,2),0);
	flg|=consider(na,b,{1,3,0,2});
	flg|=consider(na,b,{3,1,2,0});
	}
	cout<<(flg?"yes":"no")<<'\n';
	ET;
}
//ALL FOR Zhang Junhao.
//0:L 1:R 2:U 3:D
```
