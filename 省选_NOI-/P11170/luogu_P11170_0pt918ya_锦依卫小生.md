# P11170  
## 基本思路  
注意到输入的 $f(u,v)$ 约束只作用于现有边。不难得出结论：若答案存在，那么将 $f(u,v)$ 作为 $u$，$v$ 的边权一定是合法答案之一。简单证明：若出现 $f(x,y) \bigoplus f(y,z) < f(x,z)$，此时一定无解；反之将 $f(u,v)$ 作为 $u$，$v$ 的边权一定合法。   
问题转化判断无向图是否满足异或意义上的任意直接相连的两点的最短路径就是其边权。先给出结论：当且仅当所有的环，其上所有边权异或和为 $0$ 时满足条件。  
反证：以 $3$ 点为例。假设存在异或和非 $0$ 时满足条件。令 $a < b < c$，则 $a \bigoplus b > c$，$a \bigoplus c > b$，$b \bigoplus c > a$。则 $c = a \bigoplus b \bigoplus k$，$k$ 满足最高位 $1$ 的位置 $a$，$b$ 在该位出现 $1$ 与 $0$。条件转为 $a \bigoplus k > a$，$b \bigoplus k > b$，至少一个不等式无法满足。多于三点类推可得（逃），得证。  
判断过程显然不需要找到所有环。借助广搜，若当前由 $u$ 遍历到的点 $v$ 未遍历过，则 $f_{v} \gets f_{u} \bigoplus w$，入队；否则判断 $f_{v} = f_{u} \bigoplus w$，若不等则输出并退出程序。详见代码。 
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAX=5e5+5;
int ans[MAX],f[MAX];
bool vis[MAX];
queue<int> q;
struct edge{
	int nxt,to,w;
};
edge e[MAX*2];
int n,m,tot,h[MAX];
void addedge(int u,int v,int w){
	e[++tot].to=v;
	e[tot].nxt=h[u];
	e[tot].w=w;
	h[u]=tot;
}
void bfs(int x){
	q.push(x);
	vis[x]=1;
	while(!q.empty()){	
		int u=q.front();
		q.pop();
		for(int i=h[u];i;i=e[i].nxt){
			int v=e[i].to;
			if(vis[v]){
				if(f[v]!=(f[u]^e[i].w)){
					cout<<"No";
					exit(0);
				}
			}
			else{
				vis[v]=1;
				f[v]=(f[u]^e[i].w);
				q.push(v);
			}
		}
	}
}
int read(){
	int x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-'){
			f = -1;
		}
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = x*10+c-'0';
		c = getchar();
	}
	return x*f;
}

int main(){
	cin>>n>>m;
	bool flag=0;
	for(int i=1;i<=m;++i){
		int u=read(),v=read(),w=read();
		addedge(u,v,w);
		addedge(v,u,w);
		ans[i]=w;			
	}
	for(int i=1;i<=n;++i)
		if(!vis[i]){
			bfs(i);
		} 
	cout<<"Yes"<<endl;
	for(int i=1;i<=m;++i)
		printf("%d ",ans[i]);
} 
```
