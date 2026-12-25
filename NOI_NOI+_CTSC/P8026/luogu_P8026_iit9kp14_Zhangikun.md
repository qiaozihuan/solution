## 思路：
1. 此题我们需要找在 $d$ 个图中两点都联通的有序点对的数量。若把每个图之间的关系逐个用并查集维护，则问题转换为：需要找满足点对中的点由 $d$ 个并查集中根节点组成的序列一样的有序点对。

什么意思？举个例子：

若 $d=2$，$x$ 在第一个图中所在并查集根节点为 $1$，第二个图中所在并查集根节点为 $2$，则它会组成一个序列：$1,2$（我们把这样组成的序列称为 $v_x$），若点 $y$ 这样计算下序列也是 $1,2$，说明它们在 $
d$ 张图中都连通，$(x,y)$ 和 $(y,x)$ 就是我们要找的有序点对。

2. 假如有 $k$ 种 $v_i$，第 $j$ 种 $v_i$ 有 $a_j$，那么总方案数是：
$$ans=\sum^k_{j=1}{a_j}^2$$

3. 暴力做法：维护 $d$ 个并查集和下标为 $v_i$ 的桶（map），对于每次第 $c$ 张图连边操作，把两点第 $c$ 个并查集合并，把两个并查集中一个并查集里的点 $v_{ic}$（$v_{xy}$ 表示 $v_x$ 的第 $y$ 项）全部改成另一个并查集的根节点（要遍历全树就要存边，故不可使用路径压缩），改完之后改桶，每次查询就算一遍贡献（不必考虑实现，考虑的东西都在后面的优化中可以解决）。

显然，时间是炸了的。

4. 优化点一：并查集合并时，把点少的合并进点多的，这样对于每个集合，自己只需合并 $\log n$ 次，把每个**被合并**的并查集暴力修改。

5. 优化点二：我们可以再减些时间，把 $v_i$ 给它哈希了，这样用桶会快很多。但是变了哈希怎么修改呢（$v_i$ 哈希后用数字 $hash_i$ 表示，哈希的进制数用 $base$ 表示）？

假如要把 $v_{ij}$ 改为 $x$，那么把 $hash_i$ 改成 $hash_i-v_{ij}\times base^{d-j}+x\times base^{d-j}$ 即可。

6. 优化点三：每次连完边再算一遍显然是不现实的，我们可以直接用上一次询问的答案拓展得到：

设 $mp_i$ 表示能使 $hash_j=i$ 成立的 $j$ 的个数。若一个点 $x$ 连边前 $hash_x=\alpha$，连边后 $hash_x=\beta$，那么 $mp_\alpha$ 要减去 $1$，$mp_\beta$ 要加上 $1$。根据完全平方公式：$(a+b)^2=a^2+b^2+2ab,(a-b)^2=a^2+b^2-2ab$，得：$mp_\alpha$ 减去 $1$ 会使得 $ans$ 加上 $1$ 并且减去 $2\times mp_\alpha$，$mp_\beta$ 加上 $1$ 会使得 $ans$ 加上 $1+2\times mp_\beta$。

## 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
using namespace std;
const int cxk=5e3+5,cln=205,base=13331;
int fa[cln][cxk],sz[cln][cxk],d,n,m,ans;
vector<int>nbr[cln][cxk],v[cxk];
ull has[cxk],pw[cln];
unordered_map<ull,int>mp;
int find(int k,int x)
{
	return fa[k][x]==x?x:find(k,fa[k][x]);
}
void update(int cur,int k,int x)
{
	ans+=1-2*mp[has[cur]];//减去贡献
	mp[has[cur]]--;//桶-1
	has[cur]-=v[cur][k]*pw[d-k];//改hash
	v[cur][k]=x;//改v[cur]
	has[cur]+=v[cur][k]*pw[d-k];//改hash
	ans+=1+2*mp[has[cur]];//加上贡献
	mp[has[cur]]++;//桶+1
}
void dfs(int cur,int k,int x)
{
	update(cur,k,x);//对cur修改
	for(int nxt:nbr[k][cur])
		dfs(nxt,k,x);
}
void unio(int k,int x,int y)
{
	x=find(k,x),y=find(k,y);
	if(sz[k][x]>sz[k][y])//小的合并大的
		swap(x,y);
	dfs(x,k,y);//遍历+修改
	fa[k][x]=y;
	sz[k][y]+=sz[k][x];
	nbr[k][y].push_back(x);//连边
}
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>d>>n>>m;
	pw[0]=1;
	for(int i=1;i<=n;i++)
	{
		v[i].push_back(0);
		for(int j=1;j<=d;j++)
		{
			v[i].push_back(i);
			pw[j]=pw[j-1]*base;//base的j次方=pw[j]
			has[i]=has[i]*base+i;
			fa[j][i]=i;
			sz[j][i]=1;
		}
		mp[has[i]]++;
	}
	ans=n;//初始为n
	for(int x,y,k;m--;)
	{
		cin>>x>>y>>k;
		if(find(k,x)!=find(k,y))//不连通才合并
			unio(k,x,y);//合并
		cout<<ans<<"\n";
	}
}
```
