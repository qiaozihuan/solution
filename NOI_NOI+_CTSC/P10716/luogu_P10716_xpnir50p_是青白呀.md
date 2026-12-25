首先 $A$ 是 $S[1,i]$ 的 border。其次，假设 $A_1$ 在某次询问中合法，且 $A_2$ 是 $A_1$ 的一个 border，则 $A_2$ 一定也合法。因此，考虑对 $S$ 建立失配树，可行的 $A$ 一定是从根节点开始的一条链（但根节点是空串，不能计入答案）。

对于每个询问，不难想到倍增找到最长的合法串。问题转为如何快速判断一个串 $C$ 是否合法。一个串合法等价于它要在 $S[1,i]$ 中不重叠地出现 $k$ 次。不难发现若长度为 $x$ 的前缀合法，则长度大于 $x$ 的所有前缀均合法。因此我们设 $dp_{C,i}$ 表示满足 $C$ 不重叠地出现了 $i$ 次的最短合法串，首先有 $dp_{C,1}=|C|$，然后不妨贪心地写出转移方程：$dp_{C,i}=\min\{x|x\in \operatorname{subtree}_{|C|},x\geq dp_{C,i-1}+|C|\}$。暴力可以做到 $O(n^2)$。

不难注意到串 $|C|$ 的有效 dp 值不超过 $\frac{n}{|C|}$ 个，因此 dp 值的个数约为 $n\log n$ 个，是支持我们暴力求出的。我们用 set 维护每个点的子树中的点的编号集合，启发式合并即可，查询时直接在 set 上 lower_bound 即可。

最终回答询问可以直接树上倍增，每次判断跳到的点 $x$ 是否满足 $dp_{x,k}\leq i$ 即可。总复杂度 $O(n\log^2n+q\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) x*2
#define rs(x) x*2+1
#define lowbit(x) x&(-x)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=2e5+5,M=3e5+5,mo=1e9+7,inf=1e9+7,bs=19491001;
const double eps=1e-8;
inline void read(int &p){
	int x=0,w=1;
	char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n;
char s[N];
int kmp[N];//i长前缀的border长度（fa） 
int q;
int fa[N][20],dep[N];
vector<int>e[N];
set<int>st[N];
vector<int>val[N];
void dfs(int x,int f){
	fa[x][0]=f;
	if(f>=0)dep[x]=dep[f]+1;
	rep(i,1,17){
		if(fa[x][i-1]>=0)fa[x][i]=fa[fa[x][i-1]][i-1];
		else fa[x][i]=-1;
	}
	st[x].insert(x);
	for(auto j:e[x]){
		dfs(j,x);
		if(st[x].size()<st[j].size())swap(st[x],st[j]);//启发式合并求得子节点序列 
		for(auto k:st[j])
		    st[x].insert(k);
	}
	if(!x)return;
	val[x].push_back(x);
	int nwp=x;
	while(1){//每个点跳一次，长度至少增加 x，总的跳跃次数是调和级数，故总共2log. 
		set<int>::iterator it=st[x].lower_bound(x+nwp);
		if(it==st[x].end())break;
		nwp=*it,val[x].push_back(nwp);
	}
}
int main(){
	read(n);
	scanf("%s",s+1);
	for(int i=2,j=1;i<=n;i++){//j:待匹配的位置 
		while(j!=1&&s[i]!=s[j])
		    j=kmp[j-1]+1;
		if(s[i]==s[j])j++;
		kmp[i]=j-1;
	}
	rep(i,1,n)
	    e[kmp[i]].push_back(i);
	dfs(0,-1);
	read(q);
	while(q--){
		int x,k;
		read(x),read(k);
		if(k==1){
			puts("1");
			continue;
		}
		int nwp=x;
		repp(i,17,0){
			int nxtv=fa[nwp][i];
			if(nxtv<=0)continue;
			if(val[nxtv].size()<k)nwp=nxtv;
			else if(val[nxtv][k-1]>x)nwp=nxtv;
		}	
		printf("%d\n",dep[nwp]-1);
	}
	return 0;
}
```
