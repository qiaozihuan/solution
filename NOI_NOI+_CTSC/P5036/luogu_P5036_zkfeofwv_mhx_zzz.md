## 思路
感觉用 `kruskal` 比较简单。主要是排序方式的问题，由题目可知，不同的颜色合并所产生的贡献大于同种颜色所产生的贡献。所以在排序中，先判断边权值的大小，如果相同，就再判断两个点的入点和出点之和是否相同，如果相同，就判断两个点哪个邻居最小。否则就判断两个点的入点和出点的和哪个小。至于怎么连边，可以使用调和级数初始化。最后在合并过程中顺便输出就行了。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1e6+7;
int s[N],a[N];
int find(int x){
	if(x==s[x]) return x;
	return s[x]=find(s[x]);
}
void merge(int x,int y){
	if(find(x)!=find(y)){
		printf("%d %d\n",x,y);
		s[find(y)]=find(x);
	}
}
struct edge{
	int u,v,w;
};
vector<edge>G;
int n,cnt;
bool cmp(edge x,edge y){
	if(x.w==y.w){
		if(x.u+x.v==y.u+y.v){
			return min(x.u,x.v)<min(y.u,y.v);
		}
		return x.u+x.v<y.u+y.v;
	}
	return x.w>y.w;
}
void MST(){
	for(int i=1;i<=n;i++){
		s[i]=i;
	}
	sort(G.begin(),G.end(),cmp);
	for(auto i:G){
		merge(i.u,i.v);
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++){
		for(int j=i*2;j<=n;j+=i){
			if(a[i]==a[j]){
				G.push_back({i,j,-1});
			}
			else{
				G.push_back({i,j,0});
			}
		}
	}
	MST();
	return 0;
} 
```
