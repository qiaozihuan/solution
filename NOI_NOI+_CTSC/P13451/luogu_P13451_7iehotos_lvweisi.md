### [题目](https://www.luogu.com.cn/problem/P13451)大意
给出 $n$ 个信号接收站，每一个接收站有 $r$ 的范围，以及得分 $s$，可以选择任意个接收站进行升级，同时能被这个接收站的覆盖的接收站也必须要升级，求升级后的得分最大值。
### 解题思路
考虑用网络流，我们可以发现，得分既有正值也有负值，因为存在负值，处理起来很麻烦，所以考虑将正的得分的塔建立在向超级源点的边，负的塔建建立在向超级汇点的边，那么可以将思路形式化为处理最终的求得最大值不免避开的花销，也就是那些“被迫”选上负值的信号塔的花销，而信号塔与信号塔间存在能否传递的关系，可以向能覆盖到的信号塔连上一个正无穷的边，表示流量如果流经当前的信号塔，那么可以流向后面的信号塔进行流量的传输。

综上，设 $S$ 为超级源点，$T$ 为超级汇点。

1. 对于得分是正值的信号塔 $i$，连接 $S$ 与 $i$，边权是 $s_i$；
2. 对于得分是负值的信号塔 $i$，连接 $i$ 与 $T$，边权是 $-s_i$；
3. 对于信号塔 $i$，以及它能覆盖到的信号塔 $j$，连接 $i$ 和 $j$，边权设置为一个极大值。
### 代码如下

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct sbb {//个人变量名爱好
	int a,b;
	int qz;
};
int n,m,s,t,cur[505],dl[10000],dp[1000];
vector<sbb>bian;
vector<int>qu[505];
int bfs() {
	for(int i=s; i<=t; i++)dp[i]=-1,cur[i]=0;
	dl[0]=1,dp[s]=0,dl[1]=s;
	int f=0;
	while(f<dl[0]) {
		int wz=dl[++f];
		for(auto i:qu[wz]) {
			int nwz=bian[i].b;
			if(dp[nwz]!=-1||bian[i].qz==0)continue;
			dp[nwz]=dp[wz]+1;
			dl[++dl[0]]=nwz;
		}
	}
	return (dp[t]!=-1);
}
int dfs(int wz,int mq) {
	if(wz==t||mq==0)return mq;
	int nans=0;
	for(int &I=cur[wz]; I<qu[wz].size(); I++) {
		int i=qu[wz][I];
		int nwz=bian[i].b,z;
		if(dp[nwz]!=dp[wz]+1||bian[i].qz==0)continue;
		z=dfs(nwz,min(mq,bian[i].qz));
		mq-=z,bian[i].qz-=z,bian[i^1].qz+=z,nans+=z;
		if(mq==0)return nans;
	}
	return nans;
}
void add(int a,int b,int c) {
	bian.push_back({a,b,c});
	bian.push_back({b,a,0});
	int sz=bian.size();
	qu[a].push_back(sz-2);
	qu[b].push_back(sz-1);
	return ;
}
struct ZT{
	int x,y,r,s;
}zt[503];
int jl(int i,int j){
	int x=zt[i].x,y=zt[i].y,X=zt[j].x,Y=zt[j].y;
	if(pow(x-X,2)+pow(y-Y,2)<=zt[i].r*zt[i].r)return 1;
	return 0;
}
signed main() {
	int T;
	cin>>T;
	for(int k=1; k<=T; k++) {
		cin>>n;
		s=0,t=n+1;
		bian.clear();
		for(int i=0;i<=n+1;i++)qu[i].clear();//多测记得清空
		int zh=0;
		for(int i=1;i<=n;i++){
			cin>>zt[i].x>>zt[i].y>>zt[i].r>>zt[i].s;
			if(zt[i].s>=0)add(s,i,zt[i].s),zh+=zt[i].s;
			else add(i,t,-zt[i].s);
		}
		for(int i=1;i<=n;i++){
			for(int j=i+1;j<=n;j++){
				if(jl(i,j)==1)add(i,j,1e14);
				if(jl(j,i)==1)add(j,i,1e14);//上述方法建边
			}
		}
		int ans=0;
		while(bfs()==1)ans+=dfs(s,1e14);
		cout<<"Case #"<<k<<": "<<zh-ans<<'\n';
	}
	return 0;
}
```
### 提示
1. 多测记得要清空；
2. 输出有空格，要一个一个对应；
3. [双倍经验](https://www.luogu.com.cn/problem/P7233)。
