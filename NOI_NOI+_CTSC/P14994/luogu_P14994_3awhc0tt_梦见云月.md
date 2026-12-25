原来我可能不是啥必？

考虑对于一个连通块，由[这道题目](https://www.luogu.com.cn/problem/P4151)我们可以知道，任意一个环都可以被独立选择，因此把所有环取出，构建线性基。

这一步需要 dfs 生成树，然后继续考虑如何处理 $d_{x,y}$。

假设树上异或前缀是 $dis_x,dis_y$，那么 $d_{x,y}=\operatorname{calc}(dis_x \oplus dis_y)$，其中的 $\operatorname{calc}$ 就是把两点间异或距离丢到线性基里跑一次，找到最小值。

但是这玩意是 $n^2$ 的，有没有强有力的性质呢？

考虑这样的事情，$x=s \oplus \operatorname{calc}(x),y=t \oplus \operatorname{calc}(y)$，则有：

$$x\oplus y=(s\oplus t)\oplus (\operatorname{calc}(x)\oplus \operatorname{calc}(y))$$

这个地方感性思考，若 $s,t$ 分别能消除 $x,y$ 的某一位使它为 $0$，那么左右分别异或之后由于每一位独立，依然能够消除。

或者可以手动分讨一下，只不过有点恶心。

总之，变形一下我们能得到 $\operatorname{calc}(x\oplus y)=\operatorname{calc}(x)\operatorname{calc}(y)$。

既然如此，我们只需要求出每个元素的 $w_i=\operatorname{calc}(dis_i)$，然后对于二进制意义下，每一位独立考虑，一个零，一个一匹配的时候才会有对应贡献。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int ans;
int n,m;
struct node{
	int nex,to,val;
}e[1000005];
int tot;
int he[1000005];
inline void add(int x,int y,int w){
	e[++tot].nex=he[x];
	e[tot].to=y;
	e[tot].val=w;
	he[x]=tot;
	return;
}
int vis[1000005];
int dis[1000005];

struct Node{
	int p[100005];
	inline void insert(int x){
		for (int i=30;i>=0;i--){
			if (!(x>>i&1)){
				continue;
			}
			if (!p[i]){
				p[i]=x;
				return;
			}
			else{
				x^=p[i];
			}
		}
		return;
	}
	inline int get(int x){
		for (int i=30;i>=0;i--){
			x=min(x,x^p[i]);
		}
		return x;
	}
	inline void clear(){
		for (int i=0;i<=30;i++){
			p[i]=0;
		}
		return;
	}
}T;
vector<int>now;
vector<int>val;

inline void dfs(int x,int fa){
	now.push_back(x);
	vis[x]=1;
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		int w=e[i].val;
		if (v==fa){
			continue;
		}
		if (!vis[v]){
			dis[v]=dis[x]^w;
			dfs(v,x);	
		}
		else{
			T.insert(dis[x]^dis[v]^w);
		}
	}
	return;
}

signed main(){
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		int x,y,w;
		cin>>x>>y>>w;
		add(x,y,w);
		add(y,x,w);
	}
	for (int i=1;i<=n;i++){
		if (vis[i]){
			continue;
		}
		now.clear();
		T.clear();
		val.clear();
		dfs(i,0);
		for (int j=0;j<now.size();j++){
			int x=now[j];
			val.push_back(T.get(dis[x]));
		}
		for (int j=0;j<=30;j++){
			int c1=0;
			int c0=0;
			for (int k=0;k<val.size();k++){
				if (val[k]>>j&1){
					c1++;
				}
				else{
					c0++;
				}
			}
			ans=(ans+c1*c0%mod*2%mod*(1<<j)%mod)%mod;
		}
	}
	cout<<ans;
	return 0; 
} 
```
