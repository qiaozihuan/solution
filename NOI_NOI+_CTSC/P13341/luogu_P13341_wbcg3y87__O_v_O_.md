不难。

注意到我们可以准备 $x$ 个数，设为 $1,2,\cdots,x$，那么我们可以把其中 $y$ 个数分一组（其中 $y\mid 12$ 且 $y\mid x$）那么我们就可以这样构造出一组 $n={{\frac xy}\choose{\frac {12}{y}}}$ 的解。具体的，假如分的组为 $S_1,S_2,\cdots,S_{\frac xy}$，那么我们可以对于每个人，取其中 $\frac {12}y$ 组，显然满足题目条件，因为收集了任意 $\frac {12}y$ 组后，都会有人满足要求。我们成这样的构造为一个大组。

考虑推广，注意到假如我们构造了两组大小为 $n_1$ 和 $n_2$ 的解（设两组解编号分别为 $1\sim x_1$ 和 $1\sim x_2$），那么我们就能构造出 $n=n_1+n_2$ 的解，具体的，因为上一步中不同的大组互不影响，所以我们可以将第二组解的编号变为 $x_1+1\sim x_1+x_2$ 就能满足要求。

做完了，预处理出来所有能造出来的大组，然后背包合并不同的大组的方案即可。

注意下标从 $0$ 开始。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>

const int N=55;
struct node{
	int x,y;
	int a,b;
};
vector<node> vc;
int dp[N][N];
node ls[N][N];
int n;
vector<vector<int>> res;

int C(int x,int y){
	int res=1;
	vector<int> a,b;
	for(int i=x-y+1;i<=x;i++) a.push_back(i);
	for(int i=1;i<=y;i++) b.push_back(i);
	for(int i:a){
		for(int &j:b){
			int g=__gcd(i,j);
			i/=g,j/=g;
		}
		res*=i;
		if(res>n) return -1;
	}
	return res;
}
vector<vector<int>> cho;
void dfs(int x,int a,int b,vector<int> y){
	if(y.size()==a){
		cho.push_back(y);
		return;
	}
	for(int i=x+1;i<=b;i++){
		y.push_back(i);
		dfs(i,a,b,y);
		y.pop_back();
	}
}
int tot;
map<int,vector<int>> mp;

signed main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>n;
    for(int i=1;i<=12;i++){
    	if(12%i) continue;
    	for(int j=i;j<=n;j++){
    		int x=C(j,i),y=12/i*j;
    		if(x==-1||y>50) continue;
    		vc.push_back({x,y,i,j});
		}
	}
	dp[0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=50;j++){
			for(node k:vc){
				if(i<k.x) continue;
				if(j<k.y) continue;
				if(dp[i-k.x][j-k.y]){
					dp[i][j]=1;
					ls[i][j]=k;
					break;
				}
			}
		}
	}
	for(int j=1;j<=50;j++){
		if(dp[n][j]){
			int a=n,b=j;
			while(a&&b){
				mp.clear();cho.clear();
				node s=ls[a][b];
				int x=s.a,y=s.b;
				for(int i=1;i<=y;i++){
					for(int k=1;k<=12/x;k++) mp[i].push_back(++tot);
				}
				dfs(0,x,y,{});
				for(vector<int> i:cho){
					vector<int> p;
					for(int j:i){
						for(int k:mp[j]){
							p.push_back(k);
						}
					}
					res.push_back(p);
				}
				a-=s.x,b-=s.y;
			}
			for(vector<int> i:res){
				for(int j:i) cout<<j-1<<' ';
				cout<<endl;
			}
			return 0;
		}
	}
    return 0;
}
```
