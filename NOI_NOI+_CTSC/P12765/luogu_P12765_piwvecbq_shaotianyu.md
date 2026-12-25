### 前言

分享一种可以支持多次询问任意区间 $[l,r]$ 答案的做法（并非我的原创）。

### 题意

给定由三个字母组成的字符串，问最长的子区间，满足三种数字出现次数不同（没出现的算 $0$ 次）。求这个长度。

### 分析

考虑固定一端，收缩另一端。以固定左端点为例，初始让右端点位于最右侧，然后不断向左收缩。

因为区间在不断变短，所以首次遇到的合法区间就是当前左端点下的最优解。如果初始区间不合法，根据三种字符的出现次数，只可能有两种状态：

- 两同一异，设次数分别为 $p,p,t$
- 三数相等，设次数分别为 $t,t,t$。

如果遇到两同一异的情况，也就是 $p, p, t$ 的状态，我们需要分三种子情况处理。

当 $t > p$ 时，说明出现次数唯一不同的那个字符偏多。如果我们一直删除这个偏多字符，另外两种字符的次数始终为 $p$ 和 $p$，区间依然不合法。因此我们可以直接跳过末尾连续的该字符。如果跳完后它的次数降到了 $p$，区间就变成了三者全等；如果跳过过程中遇到了其他字符，删去一个其他字符后，区间就会立刻变成两两不同，从而合法。

当 $t = p - 1$ 时，由于两者差距极小，直接暴力向左缩小至多几步即可，它会很快转化为上面 $t > p$ 的情况，或者直接变成合法区间。

当 $t \le p - 2$ 时，说明唯一不同的那个字符偏少。此时直接跳过末尾连续的偏少字符，然后再删去一个非该字符的其他字符，区间就会立刻变为两两不同，从而合法。

如果遇到三数相等的情况，即次数为 $t, t, t$，此时如果末尾三个字符刚好是互不相同的，那么删掉这三个字符后，区间依然会保持三数相等的状态，仍不合法。

不可能一个个去删，可以预处理一个跳转数组 $m$。如果末尾三个字符互不相同，$m_i$ 就指向上一次 $m_{i-3}$ 的位置；否则 $m_i$ 就指向 $i-1$。这样就能用常数时间跳过所有连续的三色互异段，直到落点处末尾三个字符不再互异，再删去一个字符，区间就合法了。

预处理几个数组：三种字符的前缀和数组、从左往右的同色段终点数组、色块终点数组。上述过程是固定左端点向左缩右端点，同理我们也可以固定右端点向右缩左端点。

对应的，我们需要预处理反向的前缀和、反向的同色段起点数组、反向的色块起点数组。

询问时，我们只需要分别枚举左端点偏移 $0, 1, 2$ 和右端点偏移 $0, 1, 2$ 这六种情况，取这六种收缩方式得到的最大合法区间长度即可。

在这里，需要用到一个关键的引理：从任意合法区间出发，只要左右两侧各还有至少三个位置，就能在左右各扩展不超过三个位置，得到一个严格更长的合法区间。证明可以打表。

由于每一次跳转都是基于连续的相同字符段或者三色块，且状态转移在常数步内必定结束，因此单次收缩查询的时间复杂度是 $O(1)$ 的。整体时间复杂度是线性的。

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;

const int N=1e6+10;

int sbmcx,n,q;
int a[N],pre[5][N];
int n1[N],n2[N],m1[5][N],m2[5][N];

bool check(int l,int r){
	int x=pre[1][r]-pre[1][l-1],y=pre[2][r]-pre[2][l-1],z=pre[3][r]-pre[3][l-1];
	if(x!=y&&y!=z&&z!=x) return 1;
	else return 0;
}

int askl(int l,int r){
	if(l>=r) return 0;
	if(check(l,r)) return r-l+1;
	int x=pre[1][r]-pre[1][l-1],y=pre[2][r]-pre[2][l-1],z=pre[3][r]-pre[3][l-1];
	int t=x^y^z,p=(x+y+z-t)/2;
	int tc=0;
	if(x==t) tc=1;
	else if(y==t) tc=2;
	else tc=3;
	if(t>p){
		int cnt=r-m1[tc][r];
		if(!cnt) return askl(l,r-1);
		else if(t-cnt>=p) return askl(l,m1[tc][r]);
		else return askl(l,r-t+p);
	}
	else if(t==p-1){
		if(a[r]==tc) return askl(l,m1[tc][r]);
		else return askl(l,r-1);
	}
	else if(t<=p-2){
		if(a[r]!=tc) return askl(l,r-1);
		else return askl(l,m1[tc][r]);
	}
	else return askl(l,n1[r]);
}

int askr(int l,int r){
	if(l>=r) return 0;
	if(check(l,r)) return r-l+1;
	int x=pre[1][r]-pre[1][l-1],y=pre[2][r]-pre[2][l-1],z=pre[3][r]-pre[3][l-1];
	int t=x^y^z,p=(x+y+z-t)/2;
	int tc=0;
	if(x==t) tc=1;
	else if(y==t) tc=2;
	else tc=3;
	if(t>p){
		int cnt=m2[tc][l]-l;
		if(!cnt) return askr(l+1,r);
		else if(t-cnt>=p) return askr(m2[tc][l],r);
		else return askr(l+t-p,r);
	}
	else if(t==p-1){
		if(a[l]==tc) return askr(m2[tc][l],r);
		else return askr(l+1,r);
	}
	else if(t<=p-2){
		if(a[l]!=tc) return askr(l+1,r);
		else return askr(m2[tc][l],r);
	}
	else return askr(n2[l],r);
}

int main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n;
	rep(i,1,n){
		char in;
		cin>>in;
		if(in=='B') a[i]=1;
		else if(in=='C') a[i]=2;
		else a[i]=3; 
		rep(o,1,3) pre[o][i]=pre[o][i-1];
		pre[a[i]][i]++;
	}
	rep(i,1,n){
		if(i<=3) n1[i]=i-1;
		else if(a[i-2]!=a[i-1]&&a[i-1]!=a[i]&&a[i-2]!=a[i]) n1[i]=n1[i-3];
		else n1[i]=i-1;
	}
	per(i,n,1){
		if(n-2<=i) n2[i]=i+1;
		else if(a[i+2]!=a[i+1]&&a[i+1]!=a[i]&&a[i+2]!=a[i]) n2[i]=n2[i+3];
		else n2[i]=i+1;
	}
	rep(c,1,3){
		rep(i,1,n){
			if(a[i]==c) m1[c][i]=m1[c][i-1];
			else m1[c][i]=i;
		}	
	}
	rep(c,1,3){
		m2[c][n+1]=n+1;
		per(i,n,1){
			if(a[i]==c) m2[c][i]=m2[c][i+1];
			else m2[c][i]=i;
		}	
	}
	int l=1,r=n; 
	int ans=0;
	rep(i,0,2){
		if(l+i<=n) ans=max(ans,askl(l+i,r));
		if(r-i>=1) ans=max(ans,askr(l,r-i));
	}
	if(ans) cout<<ans<<"\n";
	else cout<<"NIE";
	return 0;
}
```
