### 题意：
给定三个矩阵 $A,B,C$，`*` 表示黑色，`.` 表示白色，你需要求出一种方案使得 $A$ 和 $B$ 平移后形成的新矩阵能通过平移得到 $C$。定义形成新矩阵的某个点为黑色，当且仅当该位置在 $A$ 和 $B$ 平移后有且只有一个为黑色。

### 题目分析：
我们不难发现这个合并实际上就是异或，我们首先考虑找到特殊点来确定平移，我们可以直接找到每个矩阵从上到下从左到右第一个黑色的位置，我们考虑 $C$ 的这个位置为黑有几种情况。

第一种显然是 $A$ 的第一个黑色就在 $C$ 的第一个黑色的位置，由于异或有交换律，我们可以通过 $A$ 和 $C$ 求出对应的 $B$ 再判断是否能通过给出的 $B$ 平移得到。第二种与第一种类似，就是 $C$ 的第一个黑色，是由 $B$ 的第一个黑色提供的，用 $B$ 推出 $A$ 再判断即可。

最后一种就是它既不由 $A$ 的第一个黑色提供也不由 $B$ 的第一个黑色提供，那么 $A$ 的第一个黑色和 $B$ 的第一个黑色会被抵消，就说明它们在同一个位置，我们算出 $C$ 再判断即可。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=4e3+5e2+10,M=2e3+10,INF=1e9;
inline ll read(){
	ll w=0,f=1;
	char ch=getchar();
	while(ch<'0' || '9'<ch){
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while('0'<=ch && ch<='9'){
		w=(w<<3)+(w<<1)+(ch^48);
		ch=getchar();
	}
	return w*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>=10) write(x/10);
	putchar(x%10+'0');
}
int h[3],w[3],g[3][N][N],ans[N][N];
pair<int,int> pos1[3];
inline void getans(int a,int b,int mova,int movb){
	memset(ans,0,sizeof ans);
	for(int i=1;i<=h[a];i++){
		for(int j=1;j<=w[a];j++){
			ans[M+i][M+j]^=g[a][i][j];
		}
	}
	for(int i=1;i<=h[b];i++){
		for(int j=1;j<=w[b];j++){
			ans[M+i+mova][M+j+movb]^=g[b][i][j];
		}
	}
}
vector<pair<int,int>> a1,b1;
inline pair<int,int> check(int x){
	a1.clear();b1.clear();
	for(int i=0;i<N;i++){
		for(int j=0;j<N;j++){
			if(ans[i][j]) a1.push_back({i-M,j-M});
			if(g[x][i][j]) b1.push_back({i,j});
		}
	}
	if(a1.size()!=b1.size()) return {INF,INF};
	if((int)a1.size()==0) return {0,0};
	int mova=a1[0].first-b1[0].first,movb=a1[0].second-b1[0].second;
	for(int i=0;i<(int)a1.size();i++){
		if(a1[i].first!=b1[i].first+mova || a1[i].second!=b1[i].second+movb) return {INF,INF};
	}
	return {mova,movb};
}
signed main(){
	cin.tie(0);cout.tie(0);
	// freopen("pattern.in","r",stdin);
	// freopen("pattern.out","w",stdout);
	for(int t=0;t<3;t++){
		h[t]=read();w[t]=read();
		for(int i=1;i<=h[t];i++){
			string s;
			cin>>s;s=" "+s;
			for(int j=1;j<=w[t];j++){
				char ch=s[j];
				g[t][i][j]=(ch=='*');
				if(!pos1[t].first && ch=='*') pos1[t]={i,j};
			}
		}
	}
	int mova=pos1[0].first-pos1[1].first,movb=pos1[0].second-pos1[1].second;
	getans(0,1,mova,movb);
	pair<int,int> res=check(2);
	if(res.first!=INF){
		puts("YES");
		write(movb);putchar(' ');write(mova);
		return 0;
	}
	mova=pos1[0].first-pos1[2].first,movb=pos1[0].second-pos1[2].second;
	getans(0,2,mova,movb);
	res=check(1);
	if(res.first!=INF){
		puts("YES");
		write(res.second);putchar(' ');write(res.first);
		return 0;
	}
	mova=pos1[1].first-pos1[2].first,movb=pos1[1].second-pos1[2].second;
	getans(1,2,mova,movb);
	res=check(0);
	if(res.first!=INF){
		puts("YES");
		write(-res.second);putchar(' ');write(-res.first);
		return 0;
	}
	puts("NO");
	return 0;
}


```
