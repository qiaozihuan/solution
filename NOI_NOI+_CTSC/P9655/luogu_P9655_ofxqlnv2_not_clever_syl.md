首先考虑 dp。

可以发现把 `(` 看成 `-1` , `)` 看成 `+1`，就相当于要最大化一个树上的连通块 $|S|$，且 $S$ 的根到所有的叶子的权值和为 $0$。

考虑设 $dp_{i,j}$ 表示当前连通块的根为 $i$，根到所有叶子的权值和为 $j$ 时的最大的 $|S|$ 的大小。显然 $j<0$ 时，当前的括号序列一定是 `(...`，此时最左边的左括号在以后一直都不能匹配。

可以推出转移式：
$$
dp_{i,j}=1+\sum\limits_{k \in son(i)}{dp_{k,j-c_i}}
$$

其中 $c_i$ 表示第 $i$ 个结点的权值( `+1` 或 `-1` ，$son(i)$ 表示以 $1$ 为根时 $i$ 的所有儿子。

答案即为 $\max\limits_{i=1}^{n}(dp_{i,0})$。

这样做的时间复杂度是 $O(n^2)$，考虑优化。

发现这个转移式可以树上启发式合并。

维护 $n$ 个 map, 记录两个懒标记 $add$ 和 $sum$，$add$ 表示存储在 $j$ 位置的实际上是 $dp_{i,j-add}$，$sum$ 表示取出来的结果需要在加上 $sum$。

具体细节可以参考代码。

这个做法的复杂度是启发式合并的 $O(n \log n)$ 乘上 map 的 $O(\log n)$，即 $O(n \log^2 n)$。

以下是部分代码。

```cpp
#define MAXN 500005
int n;
char ch[MAXN];
vector<int>e[MAXN];
int ans=0;
struct ds{
	int add,sum;
	map<int,int>mp;
	int get(){
		if(!mp.count(-add))return 0;// 代码中不存在的位置为0
		return mp[-add]+sum;
	}
	void clear_ne(){
		while(!mp.empty()&&mp.begin()->first+add<0)mp.erase(mp.begin());//清除负数
	}
	void merge(ds&x){
		if(mp.size()<x.mp.size()){
			swap(add,x.add);
			swap(sum,x.sum);
			swap(mp,x.mp);
		}
		for(auto it:x.mp){
			int t=it.first+x.add-add;
			if(!mp.count(t))mp[t]=-sum;//注意在这个map里不存在这个下标时，要减去sum(因为最后拿结果的时候要加上)
			mp[t]+=it.second+x.sum;
		}
		x.mp.clear();
	}
	void create(){
		if(!mp.count(-add))mp[-add]=-sum;//把0处设为0，因为转移时用懒标记
	}
	void print(){//调试用的
		for(auto it:mp){
			cout<<it.first+add<<' '<<it.second+sum<<endl;
		}
	}
};
ds f[MAXN];
void dfs(int u,int fa){
	for(auto v:e[u]){
		if(v!=fa){
			dfs(v,u);
			f[u].merge(f[v]);
		}
	}
	f[u].create();
	f[u].add+=(ch[u]==')')?1:-1;//要先改add再清负数
	f[u].clear_ne();
	++f[u].sum;
	ans=max(ans,f[u].get());
}
```
