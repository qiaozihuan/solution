分讨串串题。具体每一种分讨的情况似乎都是平凡的，简单画一画就基本出来了，可能需要有对于串串算法基本的应用能力和对 border 性质比较基础的理解。

模拟赛时我没做出来是因为我不具备上述能力/dk

回到本题。题目要求对于每对 $(i,j)$，统计 $S_i+S_j$ 的 border 数量。保证 $\forall i<j,|S_i|\le |S_j|$。我们对于 border 长度 $x$ 分三种情况考虑。

第一种 $x\le |S_i|$。即 $S_i$ 的一个前缀与 $S_j$ 的一个后缀相同。从小到大扫过去，存储到目前所有前缀和哈希值，对于当前串所有后缀的哈希查表即可。

第二种 $|S_i|<x\le |S_j|$。此时的 border 是 $S_i$ 整体拼上 $S_j$ 的一个前缀 $s$，也是 $S_j$ 的一个后缀。画一下可以发现 $s$ 是 $S_j$ 的一个 border。

考虑对这个结构计数。枚举 $S_j$ 的所有 border $s$，设 $S_j=T+s$，那么我们要统计的是对于 $i<j$，有多少 $S_i$ 是 $T$ 的后缀。这个显然是 ACAM 板子，对于合法的点在 fail 树上的所有祖先均会贡献答案。

这里不用考虑 $i<j$ 的偏序限制，因为有保证 $|S_i|\le|S_j|$ 所以答案合法的情况下一定有 $i<j$。这样我们就不用用数据结构动态维护 ACAM 上的查询和插入了，可以直接全局预处理解决。

第三种 $x>|S_j|$，即两个 border 都跨越了 $i,j$ 的边界。把前缀的 border 写作 $S_i+B$，后缀的 border 写作 $A+S_j$。还是随便画画就可以得出 $A,B$ 分别是 $S_i,S_j$ 的 border。那么把两个 border 再次重写，可以分别得到：

$$S_i+B=(A+t_1)+B\\A+S_j=A+(t_2+B)$$

则 $t_1=t_2$。考虑 $t_1,t_2$ 是什么，$t_1$ 为 $S_i$ 去掉前缀的 border $A$，$t_2$ 为 $S_j$ 去掉后缀的 border $B$。这个统计比第二种还简单啊。枚举 $S_i$ 的所有 border 得到 $t_1$ 存哈希表，然后 $t_2$ 直接查表统计答案即可。

一种 corner case 是 $S_i+S_j$ 整体也算一个 border。但是这种情况是可以并入上面的第三种情况的，只是注意不要算重或者算漏了。

对于三种情况分别模拟算贡献即可。

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define pb push_back
using namespace std;
const int N=1e6+5,base=19260817;
int n,ans,tot,hs[N],pw[N],son[N][26],cnt[N],fail[N],pt[N];
string s[N];
unordered_map<int,int>mp,mpt;
vector<int>v[N];
int ghs(int l,int r){return hs[r]-hs[l-1]*pw[r-l+1];}
void c1(){
	for(int i=1;i<=n;i++){
		int m=s[i].size();
		string t=s[i];t=' '+t;
		for(int j=1;j<=m;j++)hs[j]=hs[j-1]*base+t[j];
		for(int j=1;j<=m;j++){
			int x=ghs(j,m);
			if(mp.count(x))ans+=mp[x];
		}
		for(int j=1;j<=m;j++)mp[hs[j]]++;
	}
	return;
}
void ins(int x){
	int now=0;
	for(int i=0;i<s[x].size();i++){
		int ch=s[x][i]-'a';
		if(!son[now][ch])son[now][ch]=++tot;
		now=son[now][ch];
	}
	cnt[now]++;
	return;
}
void dfs(int x){for(auto it:v[x])cnt[it]+=cnt[x],dfs(it);return;}
void c2(){
	for(int i=1;i<=n;i++)ins(i);
	queue<int>q;
	for(int i=0;i<26;i++)if(son[0][i])q.push(son[0][i]);
	while(!q.empty()){
		int x=q.front();q.pop();
		v[fail[x]].pb(x);
		for(int i=0;i<26;i++){
			if(son[x][i]){
				fail[son[x][i]]=son[fail[x]][i];
				q.push(son[x][i]);
			}
			else son[x][i]=son[fail[x]][i];
		}
	}
	dfs(0);
	for(int i=1;i<=n;i++){
		int m=s[i].size();
		string t=s[i];t=' '+t;
		int now=0;
		for(int j=1;j<=m;j++){
			hs[j]=hs[j-1]*base+t[j];
			now=son[now][t[j]-'a'],pt[j]=now;
		}
		for(int j=1;j<m;j++)if(ghs(1,j)==ghs(m-j+1,m))ans+=cnt[pt[m-j]];
	}
	return;
}
void c3(){
	for(int i=1;i<=n;i++){
		int m=s[i].size();
		string t=s[i];t=' '+t;
		for(int j=1;j<=m;j++)hs[j]=hs[j-1]*base+t[j];
		for(int j=1;j<=m;j++){
			if(ghs(1,j)!=ghs(m-j+1,m))continue;
			int len=m-j;
			ans+=mpt[ghs(1,len)];
		}
		for(int j=1;j<=m;j++){
			if(ghs(1,j)!=ghs(m-j+1,m))continue;
			mpt[ghs(j+1,m)]++;
		}
	}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n,pw[0]=1;
	for(int i=1;i<=N-5;i++)pw[i]=pw[i-1]*base;
	for(int i=1;i<=n;i++)cin>>s[i];
	c1(),c2(),c3(),cout<<ans;
	return 0;
}
```
