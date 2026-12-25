这道题，很明显，是一道 STL 应用题...  

  但是很多人，包括我，在这之前很显然都没有意识到一个点——  

  `set::erase` 是有**返回值**的！！！  

  ## 题意  

  有 $N$ 个人在 $M$ 个房间中做实验，初始所有的人都在 $1$ 号房间。现给出 $Q$ 个操作，分为2种：  

  `C i j`：让第 $i$ 个人去第 $j$ 个房间；  

  `W l r`：尝试让下标在 $[L,R]$ 中的房间进行实验，并计算实验点数和。一个房间的实验点数定义为（若其成功进行实验）其中包含的人的个数。一个房间能够进行实验当且仅当其中包含的人的集合在先前没有进行过实验。  

  ## 解法  

  对于集合的判定是否访问过，可以使用集合中包含的所有的人的哈希值进行异或和，用此异或和去唯一确定一个集合，并用哈希表进行查询。  

  注意到每次 `C` 操作最多只会创建 2 个可以进行实验的房间，所以不用特别地去维护一些区间信息，直接记录“有哪些下标的房间可以进行实验”即可。  

  考虑用一个 `set` 保存可以进行实验的房间。进行实验时先找到 $\ge L$ 的最小下标，依次遍历，记录贡献并从 set 中删除即可。  

  ## AC Code  

  ~注意实现~  

  ```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
#define int long long
mt19937_64 rnd(time(0));

const int N=1e5+9;
int n,m,q,pos[N],cnt[N];
set<int> seq;
ull n_hash[N],p_hash[N]; //人的哈希，房间的集合的哈希
unordered_map<ull,bool> vis;

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>q;
	cnt[1]=n;
	seq.insert(1);
	vis[0]=1;
	for(int i=1;i<=n;i++){
		n_hash[i]=rnd();
		p_hash[1]^=n_hash[i];
		pos[i]=1;
	}
	for(int i=1,x,y;i<=q;i++){
		char opt;
		cin>>opt>>x>>y;
		switch(opt){
			case('C'):{
				cnt[pos[x]]--;
				cnt[y]++;
				p_hash[pos[x]]^=n_hash[x];
				if(vis[p_hash[pos[x]]]) seq.erase(pos[x]);
				else seq.insert(pos[x]);
				p_hash[y]^=n_hash[x];
				if(vis[p_hash[y]]) seq.erase(y);
				else seq.insert(y);
				pos[x]=y;
				break;
			}
			case('W'):{
				auto it=seq.lower_bound(x);
				int res=0;
				while(it!=seq.end()&&*it<=y){
					vis[p_hash[*it]]=1;
					res+=cnt[*it];
					it=seq.erase(it); //删除时会返回下一个迭代器...
				}
				cout<<res<<'\n';
				break;
			}
		}
	}
	return 0;
}
```

## 复杂度分析  

  时间复杂度 $O(NlogN)$，空间复杂度 $O(N)$。
