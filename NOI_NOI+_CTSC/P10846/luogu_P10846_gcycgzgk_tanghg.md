发现第二问是逗你玩的，对于 $u$ 和它的最大答案 $A$，第二问答案就是 $A$ 减去 $u$ 原本和 $u$ 颜色相同的个数，这个启发式合并一下就搞完了。

观察部分分发现有颜色数很多和颜色数很少的两种情况，这提醒我们思考根号分治。

对于一个颜色数，如果它有不超过 $B$ 个节点。我们可以考虑枚举每一个节点作为负责人，那么我们维护每一层的对应颜色数 $c_d$。那么我们只需要求出负责人在 $d$ 层的后代个数 $N_d$。那么对第一问答案的贡献就是 $\min(c_d,N_d)$。后代个数可以通过 dfn 序每一层排序一下二分得到，复杂度 $O(nB\log n)$。

对于超过 $B$ 个节点的，那么这样的颜色数不超过 $\frac{n}{B}$ 个。我们考虑去启发式合并一下整棵树全部优先向当前颜色上靠的最大值，那么复杂度就是 $O(\frac{n^2\log n}{B})$。

我们取 $B=\sqrt n$ 平衡复杂度到 $O(n\sqrt n\log n)$，但实测跑的飞快。

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a),__i=(b);i<=__i;++i)
using namespace std;
typedef long long ll;
const int MAXN=1e5+5;
int n,k,a[MAXN];
vector<int>adj[MAXN];
int dfn[MAXN],sz[MAXN],xl[MAXN],dfntot,dep[MAXN];
vector<int>dep_v[MAXN];
int zl[MAXN];
int get_dep_val(int u,int d){
	if(dep_v[d].empty()){
		return 0;
	}
	if(dep_v[d].back()<dfn[u]||dep_v[d][0]>dfn[u]+sz[u]-1){
		return 0;
	}
	int fst=lower_bound(dep_v[d].begin(),dep_v[d].end(),dfn[u])-dep_v[d].begin();
	int sec=upper_bound(dep_v[d].begin(),dep_v[d].end(),dfn[u]+sz[u]-1)-dep_v[d].begin()-1;
	return sec-fst+1;
}
void dfs_dfn(int u,int f){
	dfn[u]=++dfntot;
	xl[dfntot]=u;
	sz[u]=1;
	dep[u]=dep[f]+1;
	dep_v[dep[u]].push_back(dfn[u]);
	for(auto v:adj[u]){
		if(v==f){
			continue;
		}
		dfs_dfn(v,u);
		if(!zl[u]||sz[zl[u]]<sz[v]){
			zl[u]=v;
		}
		sz[u]+=sz[v];
	}
}
pair<int,int>ans={-2e9,2e9};
int nmc[MAXN],val_col[MAXN];
void dfs_col(int u,int f,bool kp){
	for(auto v:adj[u]){
		if(v!=f&&v!=zl[u]){
			dfs_col(v,u,false);
		}
	}
	if(zl[u]){
		dfs_col(zl[u],u,true);
	}
	for(auto v:adj[u]){
		if(v==f||v==zl[u]){
			continue;
		}
		rep(i,dfn[v],dfn[v]+sz[v]-1){
			val_col[a[xl[i]]]++;
		}
	}
	val_col[a[u]]++;
	nmc[u]=val_col[a[u]];
	if(!kp){
		rep(i,dfn[u],dfn[u]+sz[u]-1){
			val_col[a[xl[i]]]--;
		}
	}
}
void ck_ans(int u,int nv){
	if(nv>ans.first){
		int nm=nv-nmc[u];
		ans={nv,nm};
	}else if(nv==ans.first){
		int nm=nv-nmc[u];
		ans.second=min(ans.second,nm);
	}
}
int vis_col[MAXN],B;
vector<int>col[MAXN];
int dep_val[MAXN];
bool vs_d[MAXN];
void work_small(int c){
	vector<int>cx_d;
	for(auto u:col[c]){
		dep_val[dep[u]]++;
		if(!vs_d[dep[u]]){
			vs_d[dep[u]]=true;
			cx_d.push_back(dep[u]);
		}
	}
	for(auto u:col[c]){
		int val=0;
		for(auto d:cx_d){
			if(d>=dep[u]){
				val+=min(get_dep_val(u,d),dep_val[d]);
			}
		}
		ck_ans(u,val);
	}
	for(auto u:col[c]){
		dep_val[dep[u]]--;
		vs_d[dep[u]]=false;
	}
}
int use_dep[MAXN];
bool bl[MAXN];
int ans_val;
void add(int u){
	if(!bl[u]&&use_dep[dep[u]]<dep_val[dep[u]]){
		bl[u]=true;
		use_dep[dep[u]]++;
		ans_val++;
	}
}
int fw_c;
void del(int u){
	if(bl[u]){
		use_dep[dep[u]]--;
		ans_val--;
		bl[u]=false;
	}
}
void dfs(int u,int f,bool kp){
	for(auto v:adj[u]){
		if(v!=f&&v!=zl[u]){
			dfs(v,u,false);
		}
	}
	if(zl[u]){
		dfs(zl[u],u,true);
	}
	for(auto v:adj[u]){
		if(v==f||v==zl[u]){
			continue;
		}
		rep(i,dfn[v],dfn[v]+sz[v]-1){
			add(xl[i]);
		}
	}
	add(u);
	if(a[u]==fw_c){
		ck_ans(u,ans_val);
	}
	if(!kp){
		rep(i,dfn[u],dfn[u]+sz[u]-1){
			del(xl[i]);
		}
	}
}
void work_big(int c){
	fw_c=c;
	for(auto u:col[c]){
		dep_val[dep[u]]++;
	}
	dfs(1,0,false);
	for(auto u:col[c]){
		dep_val[dep[u]]--;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	rep(i,1,n){
		cin>>a[i];
		a[i]++;
		vis_col[a[i]]++;
		col[a[i]].push_back(i);
	}
	B=sqrt(n);
	rep(i,2,n){
		int fa;
		cin>>fa;
		adj[fa+1].push_back(i);
	}
	dfs_dfn(1,0);
	dfs_col(1,0,false);
	rep(i,1,k){
		if(vis_col[i]<=B){
			work_small(i);
		}else{
			work_big(i);
		}
	}
	cout<<ans.first<<" "<<ans.second<<"\n";
	return 0;
}
```
