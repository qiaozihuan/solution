# 题意
给定一个字符矩阵和出入口，判断最短路。   
首先，我们可以考虑图论建模，然后就可以发现一些规律。  
我们可以模拟移动过程确定一个点到与它相邻点的距离为 $2$。  
**如图所示**：  

![](https://cdn.luogu.com.cn/upload/image_hosting/2295myjt.png?x-oss-process=image/resize,m_lfit,h_170,w_225)  
不难再发现，只要两点之间并且移动方向对面是冰块，那么他们的最短距离就是 $1$。

因此，我们可以考虑 Dijkstra 算法，再经过建边，我们可以通过枚举坐标来进行快速建边。

时间复杂度为 $O(n^3)$。

   **以下是代码**
 ```cpp
#include<bits/stdc++.h>
using namespace std;
struct dge{
	long long to,w;
};
long long r,c,b[1010][1010],sx,sy,tx,ty,x[]={1,-1,0,0},y[]={0,0,1,-1},dis[1000010];//确定坐标
char a[1010][1010];
bool auv[4010010];
vector<dge>czy[4000100];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(dis,0x3f,sizeof(dis));
	cin>>r>>c;
	for(int i=1;i<=r;++i){
		for(int j=1;j<=c;++j){
			cin>>a[i][j];
		}
	}
	cin>>sx>>sy;
	cin>>tx>>ty;
	for(int i=1;i<=r;++i){
		for(int j=1;j<=c;++j){
			if(a[i][j]!='#'){
				for(int k=0;k<4;++k){
					long long px=i+x[k],py=j+y[k];
					if(px>r||py>c||px<1||py<1||a[px][py]=='#')continue;
					czy[(i-1)*c+j].push_back({(px-1)*c+py,2});
				}
				long long kl=i;
				while(a[kl][j]!='#')kl++;
				czy[(i-1)*c+j].push_back({(kl-2)*c+j,1});
				kl=i;
				while(a[kl][j]!='#')kl--;
				czy[(i-1)*c+j].push_back({(kl)*c+j,1});
				kl=j;
				while(a[i][kl]!='#')kl++;
				czy[(i-1)*c+j].push_back({(i-1)*c+kl-1,1});
				kl=j;
				while(a[i][kl]!='#')kl--;
				czy[(i-1)*c+j].push_back({(i-1)*c+kl+1,1});
			}
		}
	}//也可以用bfs建边
	priority_queue<pair<long long,long long>,vector<pair<long long,long long>>,greater<pair<long long,long long>>>q;
	q.push({0,(sx-1)*c+sy});
	dis[(sx-1)*c+sy]=0;
	while(!q.empty()){
		long long l=q.top().second,r=q.top().first;
		q.pop();
		if(auv[l])continue;
		auv[l]=1;
		for(auto t:czy[l]){
			
			if(dis[t.to]>dis[l]+t.w){
				dis[t.to]=dis[l]+t.w;
				q.push({dis[t.to],t.to});
			}
		}
	}
	if(dis[(tx-1)*c+ty]>1e12){
		cout<<-1;
		return 0;
	}
	cout<<dis[(tx-1)*c+ty];
	return 0;
}
```
