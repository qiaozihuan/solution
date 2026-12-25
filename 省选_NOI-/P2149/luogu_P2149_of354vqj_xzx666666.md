这里讲一种题解区没有的做法。  
时间复杂度较劣（实际运行时间差不多）,但更好想。

---

如果两人最短路公共路径方向相同,形式如下:  
$$x_1\to s \to t \to y_1$$  
$$x_2\to s \to t \to y_2$$

由上可得  
$t$ 点在 $x_1 \to y_1$ 最短路，$s$ 点在 $x_1 \to t$ 最短路，  
$t$ 点在 $x_2 \to y_2$ 最短路，$s$ 点在 $y_1 \to t$ 最短路。


另种情况是如果两人最短路公共路径方向相反，即：  
$$x_1\to s \to t \to y_1$$  
$$x_2\to t \to s \to y_2$$

同理可得  
$t$ 点在 $x_1 \to y_1$ 最短路，$s$点在 $x_1 \to t$ 最短路，  
$s$ 点在 $x_2 \to y_2$ 最短路，$t$点在 $y_1 \to s$ 最短路。  
这部分两种情况统计时间复杂度为 $O(n^2)$。

---
由于要维护哪些 $x\to y$ 最短路中可以有哪些点，我们在  Dijkstra 时额外 $a_{i,j}$ ,表示是否有起点到 $i$ 的最短路经过 $j$ ,具体维护方式见题解代码。

明显这可以 bitset 优化，时间复杂度 $O(\frac{nm}w +m \log m)$。

---

总时间复杂度 $O(\frac{nm}w +m \log m+n^2)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define B bitset<1536> 
int n,m,f1[1510],f2[1510];
B b1[1510],b2[1510];
vector<pair<int,int> > p[1510];
bool us[1510];
void dij(int x,int f[],B b[]){
	priority_queue<pair<int,int> > q;
	memset(us,0,sizeof(us));
	f[x]=0;
	q.push(make_pair(0,x));
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(us[u]) continue;
		us[u]=1;
		b[u].set(u);
		for(auto x:p[u]){
			int v=x.first,w=x.second+f[u];
			if(w<f[v]){//如果有更短的路，则b[v]现在存的不是最优情况下的点，直接覆盖
				f[v]=w,b[v]=b[u];
				q.push(make_pair(-w,v));
			}else if(w==f[v]) b[v]|=b[u];//相同则说明这些都是暂时的最优点集
		}
	}
}
int main(){
	cin>>n>>m;
	int ta,tb,ea,eb;
	cin>>ta>>ea>>tb>>eb;
	while(m--){
		int u,v,w;
		cin>>u>>v>>w;
		p[u].push_back(make_pair(v,w));
		p[v].push_back(make_pair(u,w));
	}
	memset(f1,0x3f,sizeof(f1));
	memset(f2,0x3f,sizeof(f2));
	dij(ta,f1,b1);
	dij(tb,f2,b2);
	int s=0;
	for(int i=1;i<=n;i++)
		if(b1[ea][i]&&b2[eb][i])
			for(int j=1;j<=n;j++)
				if(b1[i][j]&&b2[i][j])
					s=max(s,f1[i]-f1[j]);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(b1[ea][i]&&b2[eb][j])
				if(b1[i][j]&&b2[j][i])
					s=max(s,f1[i]-f1[j]);
	cout<<s;
 return 0;
}
```
:::

于是就用了上位绿的思维难度和知识难度解决了此题。  
同时更不容易出错，毕竟不太能被hack
