新做法！！

---

考虑找到第二个图任何一棵生成树。但是要求不能是菊花。如果找不到这样的生成树，就随便取反一条边。这样就保证能找到了。

然后，这样的图一定能找到一个排列 $p$，使得 $p_i$ 和 $p_{i+1}$ 在这棵生成树上不相邻。

这个排列的特点导致，取反 $(p_i,p_{i+1})$ 这条边一定不会对第二个图的连通性产生影响。（因为没有动生成树的边），从小到大枚举所有 $i$，如果 $p_i$ 和 $p_{i+1}$ 在第一个图上不连通，就取反 $(p_i,p_{i+1})$ 这条边。这样显然是正确的。

怎么找到这个排列 $p$ 呢？参见题目 https://www.luogu.com.cn/problem/P13642
大概是先把深度为 $2,4,6,8,...$ 的放上，再放深度为 $1,3,5,7,...$ 的，特判深度为 $3$。还要特判 $n=3$。

综上，精细实现复杂度 $\Theta(n)$，不过下面的代码带了并查集常数和排序的 $\log$ QWQ。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
int n,m1,m2;
vector<int> v[500010];
vector<int> g[500010];
int p[500010];
int _x[500010],_y[500010];
int __x[500010],__y[500010];

bool vis[500010];
int dpt[500010]; 

int find(int x){
	if(p[x]==x) return p[x];
	p[x] = find(p[x]);
	return p[x];
}

vector<pair<int,int> > todo;

void dfs(int d,int fa){
	vis[d] = 1;
	for (auto i : v[d]){
		if(vis[i]==0){
			g[d].push_back(i);
			g[i].push_back(d);
			dfs(i,d);
		}
	}
}
int LL,RR,ans[500010],mx,FA[500010];

void dfs2(int d,int fa){
	dpt[d]=dpt[fa]+1;
	FA[d] = fa;
	ans[LL++]=d;
	
	mx = max(mx,dpt[d]);
	
	for (auto i : g[d]){
		if(i!=fa) dfs2(i,d);
	} 
}
bool cmp(int x,int y){
	if(dpt[x]%2!=dpt[y]%2) return dpt[x]%2<dpt[y]%2;
	else return dpt[x]<dpt[y];
}

void EERT_solver(){
	LL=1,RR=n,mx=0;
	dfs2(1,0);
	if(mx==3){
		ans[1] = 1;
		int kk,k2;
		int cnt = 1;
		for (int i=2;i<=n;i++){
			if(dpt[i]==3){
				kk = i;
				for (int k=1;k<=n;k++){
					if(dpt[k]==2&&FA[i]!=k){
						k2 = k;
						break;
					}
				}
				break;
			}
		}
		for (int i=2;i<=n;i++) if(dpt[i]==3&&i!=kk)ans[++cnt]=i;
		ans[++cnt]=kk;
		ans[++cnt]=k2;
		for (int i=2;i<=n;i++)if(dpt[i]==2&&i!=k2)ans[++cnt]=i;
	
	}
	else sort(ans+1,ans+n+1,cmp);
	for (int i=1;i<=n-1;i++){
		if(find(ans[i])!=find(ans[i+1])){
			p[find(ans[i])] = find(ans[i+1]);
			todo.push_back({ans[i],ans[i+1]});
		}
	}
	cout << "Yes\n";
	cout << todo.size() << "\n"; 
	for (auto i : todo) cout << i.first << " " << i.second << "\n"; 
}


void solve(){
	cin >> n >> m1 >> m2;
	if(n==3){
		todo.clear();
		for (int i=1;i<=m1;i++){
			cin >> _x[i] >> _y[i];
			if(_x[i]>_y[i]) swap(_x[i],_y[i]);
		}
		for (int i=1;i<=m2;i++){
			cin >> __x[i] >> __y[i];
			if(__x[i]>__y[i]) swap(__x[i],__y[i]);
		}
		if(m1>=2){
			cout << "Yes\n0\n";
			return;
		}
		
		if(m2==2){
			for (int x=1;x<=3;x++){
				for (int y=x+1;y<=3;y++){
					bool ok = 0;
					for (int k=1;k<=m2;k++){
						if(__x[k]==x&&__y[k]==y)ok=1;
					}
					if(!ok){
						if(m1==1){
							if(_x[1]==x&&_y[1]==y){
								cout << "No\n";
								return;
							}
							else{
								cout << "Yes\n1\n" << x << " " << y << "\n";
								return;
							}
						}
						else{
							++m1;
							++m2;
							_x[1] = x,_y[1] = y;
							todo.push_back({x,y});
							break;
						}
					}
				}
			}
		}
		if(m1==0) cout << "No\n";
		else{
			if(_x[1]==1&&_y[1]==2) todo.push_back({1,3}); 
			else todo.push_back({1,2}); 
			cout << "Yes\n";
			cout << todo.size() << "\n";
			for (auto i : todo) cout << i.first << " " << i.second << "\n";
		}
		return;
	}
	
	for (int i=1;i<=n;i++){
		g[i].clear();
		v[i].clear();
		vis[i] = 0;
	}
	todo.clear();
	
	for (int i=1;i<=n;i++) p[i] = i;
	
	
	for (int i=1;i<=m1;i++){
		cin >> _x[i] >> _y[i];
	}
	for (int i=1;i<=m2;i++){
		cin >> __x[i] >> __y[i];
		v[__x[i]].push_back(__y[i]);
		v[__y[i]].push_back(__x[i]);
	}
	dfs(1,0);
	int root = 0;
	for (int i=1;i<=n;i++){
		if(g[i].size()==n-1){
			root = i;
			break;
		}
	}
	if(root){
		int kx=0,ky=0; 
		for (int i=1;i<=n;i++){
			for (int j=1;j<=n;j++){
				if(i!=j&&i!=root&&j!=root){
					kx = i,ky = j;
					break;
				}
			}
		}
		bool flip = 1;
		for (int i=1;i<=m2;i++){
			if(__x[i]==kx&&__y[i]==ky||__y[i]==kx&&__x[i]==ky){
				flip = 0;
				break;
			}
		}
		if(flip){
			todo.push_back({kx,ky});
			bool win = 0;
			for (int i=1;i<=m1;i++){
				if((_x[i]==kx&&_y[i]==ky||_y[i]==kx&&_x[i]==ky)) win = 1;
				else p[find(_x[i])] = find(_y[i]);
			}
			if(!win) p[find(kx)] = find(ky);
		}
		else{
			for (int i=1;i<=m1;i++){
				p[find(_x[i])] = find(_y[i]);
			}
		}
		for (int i=1;i<=n;i++)g[i].clear();
		for (int i=1;i<=n;i++){
			if(i!=root&&i!=kx){
				g[root].push_back(i);
				g[i].push_back(root);
			}
		}
		g[kx].push_back(ky);
		g[ky].push_back(kx); 
	}
	else{
		for (int i=1;i<=m1;i++){
			p[find(_x[i])] = find(_y[i]); 
		}
	}
	EERT_solver();
}

signed main()
{
	int t,g;
	cin >> t >> g;
	while(t--) solve();
    return 0;
}
```
