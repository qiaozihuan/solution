~~集训时保咕值的题解*2~~

---

### 题意：
给你一~~片~~森林，你要将其合并（即用该树的根区连接其他树的叶子）成一棵树（指定该树的根为 $1$），使**树上的匹配最大**。

### 思路

**树上的最大匹配**很容易想到**贪心**，即从**叶子向父亲匹配，能匹配就匹配**。

那么很明显除了树的根和部分叶子，其余节点都会被匹配。

首先合并操作并不会改变树的内部构成，那么也就不会影响到已有的树的匹配，所以答案至少是**所有树的最大匹配数求和**。

我们考虑在合并时**让没有匹配到的根与没有匹配的叶子相匹配**，来产生新的匹配。

要注意的是我们在进行每一次的合并时要考虑到以后合并时是否有足够的“没有匹配的叶子”，来进行后续的匹配。即合并时要**尽量使有“没有匹配的叶子”的树先匹配**。

### code
略微有点注释的代码：
```
#include<bits/stdc++.h>
#define int long long  
using namespace std;
static const int N=1000000;
int n,m;
vector<int> gl[N],can,Epty[N];
int trcnt;
struct Tree{
	int Weight,Root;
	inline bool operator<(const Tree& xi) const {
		return Weight>xi.Weight;
	}
}T[N];
int Fro[N],Vis[N];
signed main(){
	freopen("hidden.in","r",stdin);
	freopen("hidden.out","w",stdout);
	std::cin.tie(nullptr)->sync_with_stdio(false);
	std::cout.tie(nullptr)->sync_with_stdio(false);
	cin>>n;
	for(int i=2;i<=n;i++){
		int fr;
		cin>>fr;
		Fro[i]=fr;
		gl[fr].push_back(i);
	}
	function<void(int)> Run=[&](int rt)->void{
		for(auto to:gl[rt])
			Run(to);
		if(!Vis[rt] and !Vis[Fro[rt]])//父节点未访问，当前节点也为访问，那么就组成一个匹配 
			Vis[rt]=Vis[Fro[rt]]=1;
		if(!Vis[rt])/*父节点已访问，当前节点未访问，
					 *那么父节点就是被其他兄弟节点占用了，
					 *当前节点就可以用于挂其他树的根 
					 */
			can.push_back(rt);
	}; 
	int ans=0;
	Vis[0]=1;
	for(int i=1;i<=n;i++){
		if(!Fro[i]){/*父节点为0代表其为当前树的根 */ 
			can.clear();
			Run(i);
			ans+=can.size();
			Epty[i]=can; 
			T[++trcnt]={(Vis[i]?n+1:Epty[i].size()),i};		
			if(i==1)
				T[trcnt].Weight=n+2; 
		} 
	}
	ans=(n-ans)/2;
	sort(T+1,T+1+n);
	can.clear();
	for(auto to:Epty[1])
		can.push_back(to);
	for(int i=2;i<=n;i++){
		int rt=T[i].Root;
		while(can.size() and Vis[can.back()])
			can.pop_back();
		if(!Vis[rt] and can.size()){
			Vis[rt]=1;
			Vis[Fro[rt]=can.back()]=1;
			ans++;
		} 
		else
			Fro[rt]=1;
		for(auto ety:Epty[rt]){
			can.push_back(ety); 
		} 
	} 
	cout<<ans<<'\n';
	for(int i=2;i<=n;i++){
		cout<<Fro[i]<<" ";
	} 
	return 0;
} 
```
