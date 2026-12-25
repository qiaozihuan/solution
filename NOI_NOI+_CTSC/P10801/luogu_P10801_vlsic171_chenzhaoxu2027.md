# 题意

[link](https://www.luogu.com.cn/problem/P10801)

# 分析

神秘题目。

我们首先发现一个难点就是有可能一次撞船导致另一艘船存活从而引发连锁反应。于是我们只能一次一次地模拟最早一次的撞船然后更新时间去继续模拟撞船。

因此我们使用堆维护这一过程，以时间为第一关键字，撞船的两方为第二关键字将所有可能的撞船事件加入堆中。当然不能全加，我们只能挑选那些**可能是最早的**撞船事件加入堆中。

考虑如何维护这一过程，我们使用 6 个 vector，分别存储北南、东西、北西、北东、东南、西南的船只（即一个 vector 存储两类船）。然后，对于“北南”的 vector 来说，想要撞击必然 x 坐标相等。

因此如果我们按 x 坐标为第一关键字，y 坐标为第二关键字对所有船只排序，那么第一次北南撞船一定是发生于某两个在这个 vector 中相邻的南北船只。因此将**此时相邻的可能发生撞击的南北船只**加入堆中。对其他五个 vector 同样操作即可完成初始的建堆。

然后就是怎么快速更新了。由于某一个船只的沉没，我们可以看作在 vector 中删去此元素。由刚刚我们所说的，这导致 vector 产生了一个新的相邻的候选撞船对，因此我们只需要将这个新的撞船对加入堆中。所以我们对 vector 同步开一个双向链表即可快速维护。

综上，这个恶心人的题目就做完了。时间复杂度不难发现是 $O(n \log n)$ 的。

# 代码

包括一些调试注释和解释注释。

```cpp
#include<bits/stdc++.h>
using namespace std;
//0:NS,1:EW,2:NW,3:NE,4:ES,5:WS
vector<int> ships[10];
int n;
int x[200005],y[200005],o[200005];
priority_queue<pair<int,pair<int,int> >,vector<pair<int,pair<int,int> > >,greater<pair<int,pair<int,int> > > > pq;
int O;
int R[200005][7]; 
int L[200005][7];//链表 
int lives[200005];
vector<int> ST;
bool cmp(int a,int b){
	if(O==0){
		return (x[a]==x[b]?y[a]<y[b]:x[a]<x[b]); 
	} 
	if(O==1){
		return (y[a]==y[b]?x[a]<x[b]:y[a]<y[b]); 
	}
	if(O==2||O==4){
		return (x[a]+y[a]==x[b]+y[b]?x[a]<x[b]:x[a]+y[a]<x[b]+y[b]);
	}
	if(O==3||O==5){
		return (x[a]-y[a]==x[b]-y[b]?x[a]<x[b]:x[a]-y[a]<x[b]-y[b]);
	}
}//对同一碰撞形式进行排序，使得相邻的、方向不同的船能够碰撞，从而直接插入优先队列。 
void PUSH(int a,int b){
	if(a<1||b<1||a>n||b>n||lives[a]||lives[b]||o[a]==o[b]){
		return;
	}
	if(o[a]==1&&o[b]==0){
		if(x[a]!=x[b]){
			return;
		}
//		cout<<"add case 1 crash in tick"<<max(y[a]-y[b],y[b]-y[a])/2<<",ships are "<<a<<" with "<<b<<"\n";
		pq.push({max(y[a]-y[b],y[b]-y[a])/2,{a,b}});
		return;
	}
	if(o[a]==3&&o[b]==2){
		if(y[a]!=y[b]){
			return;
		}
//		cout<<"add case 2 crash in tick"<<max(x[a]-x[b],x[b]-x[a])/2<<",ships are "<<a<<" with "<<b<<"\n";
		pq.push({max(x[a]-x[b],x[b]-x[a])/2,{a,b}});
		return;
	}
	if(o[a]==0&&o[b]==2||o[a]==3&&o[b]==1||o[a]==1&&o[b]==2||o[a]==3&&o[b]==0){//注意撞船具有方向性，由于排序的缘故，这里必然会有x[a]<x[b]。
		if((o[a]==0&&o[b]==2||o[a]==3&&o[b]==1)&&x[a]+y[a]!=x[b]+y[b]){
			return;
		}
		if((o[a]==1&&o[b]==2||o[a]==3&&o[b]==0)&&x[a]-y[a]!=x[b]-y[b]){
			return;
		}
//		cout<<"add case 3 crash in tick"<<max(x[a]-x[b],x[b]-x[a])<<",ships are "<<a<<" with "<<b<<"\n";
//		cout<<"the same sum is "<<x[a]+y[a]<<"\n";
		pq.push({max(x[a]-x[b],x[b]-x[a]),{a,b}});
		return;
	}
	return;
}//处理ab两船是否碰撞并压堆。 
void DELETE(int a){
	if(lives[a]){
		return;
	}
//	cout<<"the ship No"<<a<<" is dead.\n";
	lives[a]=1;
	if(o[a]==0){
		PUSH(L[a][0],R[a][0]);
		R[L[a][0]][0]=R[a][0];
		L[R[a][0]][0]=L[a][0];
		PUSH(L[a][2],R[a][2]);
		R[L[a][2]][2]=R[a][2];
		L[R[a][2]][2]=L[a][2];
		PUSH(L[a][3],R[a][3]);
		R[L[a][3]][3]=R[a][3];
		L[R[a][3]][3]=L[a][3];
	}
	else if(o[a]==1){
		PUSH(L[a][0],R[a][0]);
		R[L[a][0]][0]=R[a][0];
		L[R[a][0]][0]=L[a][0];
		PUSH(L[a][4],R[a][4]);
		R[L[a][4]][4]=R[a][4];
		L[R[a][4]][4]=L[a][4];
		PUSH(L[a][5],R[a][5]);
		R[L[a][5]][5]=R[a][5];
		L[R[a][5]][5]=L[a][5];
	}
	else if(o[a]==2){
		PUSH(L[a][1],R[a][1]);
		R[L[a][1]][1]=R[a][1];
		L[R[a][1]][1]=L[a][1];
		PUSH(L[a][2],R[a][2]);
		R[L[a][2]][2]=R[a][2];
		L[R[a][2]][2]=L[a][2];
		PUSH(L[a][5],R[a][5]);
		R[L[a][5]][5]=R[a][5];
		L[R[a][5]][5]=L[a][5];
	}
	else{
		PUSH(L[a][1],R[a][1]);
		R[L[a][1]][1]=R[a][1];
		L[R[a][1]][1]=L[a][1];
		PUSH(L[a][3],R[a][3]);
		R[L[a][3]][3]=R[a][3];
		L[R[a][3]][3]=L[a][3];
		PUSH(L[a][4],R[a][4]);
		R[L[a][4]][4]=R[a][4];
		L[R[a][4]][4]=L[a][4];
	}
}//对弹堆元素进行处理。 
int main(){
//	ios::sync_with_stdio(0);
//	cin.tie(0);
//	cout.tie(0);
//	freopen("sea.in","r",stdin);
//	freopen("sea.out","w",stdout);
	cin>>n;
	for(int i=1;i<=n;i++){
		char C;
		cin>>x[i]>>y[i]>>C;
		if(C=='N'){
			o[i]=0;
			ships[0].push_back(i);
			ships[2].push_back(i);
			ships[3].push_back(i);
		}
		else if(C=='S'){
			o[i]=1;
			ships[0].push_back(i);
			ships[4].push_back(i);
			ships[5].push_back(i);
		}
		else if(C=='W'){
			o[i]=2;
			ships[1].push_back(i);
			ships[2].push_back(i);
			ships[5].push_back(i);
		}
		else{
			o[i]=3;
			ships[1].push_back(i);
			ships[3].push_back(i);
			ships[4].push_back(i);
		}
//		cout<<"ships "<<i<<":"<<x[i]+y[i]<<"\n";
	}
	for(int o=0;o<6;o++){
		O=o;
		sort(ships[o].begin(),ships[o].end(),cmp);
//		cout<<"Operation:"<<O<<"\n";
		for(int i=0;i<ships[o].size();i++){
//			if(x[ships[o][i]]+y[ships[o][i]]==78){
//				cout<<"ship:"<<ships[o][i]<<"\n"; 
//			}
			L[ships[o][i]][o]=(i==0?0:ships[o][i-1]);
			R[ships[o][i]][o]=(i==ships[o].size()-1?n+1:ships[o][i+1]);
//			cout<<L[ships[o][i]][o]<<" and "<<ships[o][i]<<" maybe crash\n";
			PUSH(L[ships[o][i]][o],ships[o][i]);
			//计算相撞时间插入优先队列。 
			//构建链表。
		}
	}
	while(pq.size()){
		//优先队列弹堆。 
		//同一时间的碰撞一起处理。 
		ST.clear();
		int t=pq.top().first;
//		cout<<"tick:"<<t<<"\n";
		while(pq.size()&&pq.top().first==t){
//			ST.push_back(pq.top().second);
			auto u=pq.top();
			pq.pop();
			if(lives[u.second.first]||lives[u.second.second]){
				continue;
			}
//			cout<<"crash:"<<u.second.first<<" "<<u.second.second<<"\n";
			ST.push_back(u.second.first);
			ST.push_back(u.second.second);
		}
		for(int v:ST){
			DELETE(v);//船的沉没
		}
	}
	//输出结果。 
	for(int i=1;i<=n;i++){
		if(!lives[i]){
			cout<<i<<"\n"; 
		}
	}
	return 0;
} 
```

# 后记

本人在考场上没调出来，遗憾 300->200。
