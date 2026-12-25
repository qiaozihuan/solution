先前缀异或和转化，$a_l \oplus a_{l+1} \dots \oplus a_r $，转化为 $s_l \oplus s_r$。现在变为求 $0,1,2\dots n$，每两个数的异或最高位。

两个数异或最高位，就是从高到低第一个不同的位，如果放到 trie 树上，那就是两个叶子节点的 LCA，他们在那里“分道扬镳”。

现在只要做的就是，把当前子树分成左右子树（类比 trie），其中子树内部异或该位对应 $0$，不同子树异或起来对应该位为 $1$。

我们只需要问 $siz-1$ 次就能确定他们相同/不同；而要使代价尽量小，则优先问最长的区间。采取的策略是：先问第一个和最后一个，剩下的点找他两距离大的问。

记得要加上记忆化！重复的询问直接出答案。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=203;
int ans[N][N];
int n;
int g[N][N];
int query(int x,int y){
	if(g[x+1][y]!=-2) return g[x+1][y];
	
	cout<<"? "<<x+1<<" "<<y<<endl;
	fflush(stdout);
	int res;
	cin>>res;
	g[x+1][y]=res;
	return res;
}
void dfs(int dep,vector<int> v){
	if(v.size()<=1) return ;
	if(dep==-1){
		for(int x:v)
			for(int y:v)
				ans[x][y]=ans[y][x]=-1;
		return ;
	}
	sort(v.begin(),v.end());
	vector<int> to[2];
	
	int lst_in=0;
	to[0].push_back(v[0]);
	if(query(v[0],v.back())==dep){
		to[1].push_back(v.back());
		lst_in=1;
	}else{
		to[0].push_back(v.back());
		lst_in=0;
	}
	
	for(int i=1;i<v.size()-1;i++){
		int x=v[i];
		if(x-v[0]>v.back()-x){
			if(query(v[0],x)==dep){
				to[1].push_back(x);
			}else{
				to[0].push_back(x);
			}
		}else{
			if(query(x,v.back())==dep){
				to[lst_in^1].push_back(x);
			}else{
				to[lst_in].push_back(x);
			}			
		}
	}
	
	for(int x:to[0]) 
		for(int y:to[1])
			ans[x][y]=ans[y][x]=dep;
	
	dfs(dep-1,to[0]);
	dfs(dep-1,to[1]);
}
void solve(){
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)
			ans[i][j]=g[i][j]=-2;
	}
	vector<int> v;
	for(int i=0;i<=n;i++) v.push_back(i);
	
	dfs(29,v);
	
	puts("!");
	for(int x=1;x<=n;x++){
		for(int y=x;y<=n;y++)
			cout<<ans[x-1][y]<<" ";
		cout<<endl;
	}
	fflush(stdout);
}
int main(){
	int T=1;
    scanf("%d",&T);
	while(T--) solve();
	return 0;
}

```
