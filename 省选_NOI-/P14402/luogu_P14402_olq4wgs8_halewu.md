# P14402 [JOISC 2016] 危险的滑冰 / Dangerous Skating 题解

## 思路

首先想到暴力搜索，纯模拟这个人的滑冰路程。每次有 $4$ 种选择，最多滑动 $R \times C$ 次。发现连第一个子任务都过不去，但是第一个子任务说步数不超过 $10$ 步，所以超过 $10$ 步就直接停止深搜。虽然可以通过第一个子任务，但是复杂度巨大，无法作为正解。

再来是动态规划。因为可以向四个方向蹬冰，蹬完后这个地方会结冰，显得毫无规律，所以不考虑动态规划。

最后才想到图论。但是要如何建边呢？首先想到的是能到的点距离为 $1$，然后处理蹬完就结冰的问题。注意到，如果朝一个方向蹬过去，再蹬回来，会停在相邻位置上，所以在相邻位置之间建一条长度为 $2$ 的边就行了。

最后跑一遍最短求最短路即可。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
char c[1005][1005];
int s1,s2,e1,e2;
struct node{
	int to,len,next;
}a[20000005];
bool f[1000005];
int k,pre[1000005],d[1000005];
int n;
int m;
int s;
void add(int u,int v,int l){
	k++;
	a[k].to=v;
	a[k].len=l;
	a[k].next=pre[u];
	pre[u]=k;
}
typedef pair<int,int> PII;
priority_queue<PII,vector<PII>,greater<PII> > heap;
void diji(){
	memset(d,0x3f,sizeof(d));
	d[s]=0;
	heap.push({0,s});
	while(heap.size()){
		PII h=heap.top();
		heap.pop();
		int dis=h.first,p=h.second;
		if(f[p])continue;
		f[p]=true;
		for(int i=pre[p];i;i=a[i].next){
			int to=a[i].to;
			if(a[i].len+dis<d[to]){
				d[to]=a[i].len+dis;
				heap.push({d[to],to});
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>c[i][j];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(c[i][j]=='.'){
				if(i!=n)add((i-1)*m+j,i*m+j,2);
				if(i!=1)add((i-1)*m+j,(i-2)*m+j,2);
				if(j!=m)add((i-1)*m+j,(i-1)*m+j+1,2);
				if(j!=1)add((i-1)*m+j,(i-1)*m+j-1,2);
			}
		}
	}
	for(int i=1;i<=n;i++){
		int cnt=0;
		for(int j=1;j<=m;j++){
			if(c[i][j]=='#')cnt=j+1;
			else add((i-1)*m+j,(i-1)*m+cnt,1);
		}
		cnt=0;
		for(int j=m;j>=1;j--){
			if(c[i][j]=='#')cnt=j-1;
			else add((i-1)*m+j,(i-1)*m+cnt,1);
		}
	}
	for(int j=m;j>=1;j--){
		int cnt=0;
		for(int i=1;i<=n;i++){
			if(c[i][j]=='#')cnt=i+1;
			else add((i-1)*m+j,(cnt-1)*m+j,1);
		}
		cnt=0;
		for(int i=n;i>=1;i--){
			if(c[i][j]=='#')cnt=i-1;
			else add((i-1)*m+j,(cnt-1)*m+j,1);
		}
	}
	cin>>s1>>s2;
	cin>>e1>>e2;
	if(s1==e1&&s2==e2)cout<<0;
	else{
		s=(s1-1)*m+s2;
		diji();
		if(d[(e1-1)*m+e2]==0x3f3f3f3f3f3f3f3f)cout<<-1;
		else cout<<d[(e1-1)*m+e2];
	}
	return 0;
}
```
