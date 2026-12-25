## Freda的传呼机
## 思路引入
这道题理论是无解的。但是这道题有一个核心条件那就是**每条光缆仅在一个环中**。所以这就变成了一个仙人掌。那么仙人掌有什么性质呢？仔细看看，在圆方树上每一个点都圈着方点。虽然画的不严谨。但是值得注意但是对这道题没什么作用的是一个点还是可以在多个分量中。
![](https://cdn.luogu.com.cn/upload/image_hosting/86jajcyq.png)
## 解题思路
然后我们发现我们可以轻松处理每一个分量的点到点距离。具体的就是固定任意起点把环变为链。用前缀和轻松维护，但是要计算两次两个方向。

然后我们发现不同联通分量可以使用 LCA 快速上跳配合倍增计算距离。是不是好像突然看不懂了。那我们讲解细致一点，我们可以画出一个圆方树。想一下我们原本的距离计算方法。我们只需要考虑 LCA 和两个要求的点。我们每次只能表示圆点到圆点的路。所以我们只在每个圆点记录向上到圆点的距离。再次观察在倍增中只有 $2^0$ 会跳到方点。所以我们不记录方点和圆点 $0$ 的上跳距离。

![](https://cdn.luogu.com.cn/upload/image_hosting/y3cy0t3y.png)

我们继续思考，发现我们从新设计 LCA 让倍增只跳偶数步。这样可以让我们**两个点都保持在圆点**。因为圆方树一定是圆点方点交错的。所以第一步是让更深的跳到同层。为什么一定能到同层？原因是查询一定在圆点。层数差一定是偶数。这样我们就可以跳到同层。

然后我们在同层一起往上跳。我们还是只跳偶数步保证一定只会跳到圆点上。紧接着我们发现最后判断两个不等再往上跳的话会出现两种情况。
- LCA 为圆点时，我们可以直接求再往上两个的距离。
- LCA 为方点时，我们不能直接跳，仔细看原图就可以发现不能。所以考虑直接再次在分量里求一次距离。因为它们一定是同一个方点的儿子，也就是同一个环。

![](https://cdn.luogu.com.cn/upload/image_hosting/y1jpet69.png)

我只能这么解释了。如果你看懂了，那么你就是天才，可以直接去写。没看懂不要急。我来讲解框架。然后必须看一下代码。一定记住，看了题解，要么练习代码实现，要么彻底学懂。
### 代码流程
跑一边点双联通分量。

预处理每一个分量方便快速查询同一个连通分量（一个环）任意两个点的距离。

预处理父节点深度还有圆点到根（自己定义的）方向的圆点距离。

从新实现特别的 LCA。

然后我们再食用代码。
## 代码
```
#include<bits/stdc++.h>
using namespace std;
struct S{
	long long a,b;//是个人习惯一个是到的点，一个是边权 
};
vector<S> v[100005];//存图 
vector<long long> g[100005];//圆方树的图 
vector<vector<long long>> scc;//点双联通分量的记录 
vector<vector<long long>> scc_sum;//点双联通分量的前缀和处理环上的距离（破环0代表最后和第一个） 
unordered_map<long long,long long> pos[100005];//记录每一个点在环上的下标 
long long n,m,//输入的 
q,//查询数量 
dep[100005],//深度记录（圆方树的） 
cnt,//辅助 tarjan的 
low[100005],//不知道专业名字的神秘东西 
f[100005][21],//记录父节点 
s[100005][21],//记录向上的距离 
dfn[100005];//不知道专业名字的神秘东西
stack<long long> st;//不知道专业名字的神秘东西
//====================tarjan==================== 
void tarjan(long long x){
	dfn[x]=low[x]=++cnt;
	st.push(x);
	if(v[x].size()==0){//不知道专业名字的神秘东西（没用可以删） 
		scc.push_back(vector<long long>());
		scc_sum.push_back(vector<long long>());
		scc[scc.size()-1].push_back(x);
		scc_sum[scc.size()-1].push_back(x);
		return;
	}
	for(auto i:v[x]){
		if(!dfn[i.a]){
			tarjan(i.a);
			low[x]=min(low[x],low[i.a]);
			if(low[i.a]>=dfn[x]){
				scc.push_back(vector<long long>());
				scc_sum.push_back(vector<long long>());
				long long y;
				while(1){
					y=st.top();
					st.pop();
					scc[scc.size()-1].push_back(y);//加入这个 
					scc_sum[scc.size()-1].push_back(0);//同步长度 
					if(i.a==y)break;
				}
				scc[scc.size()-1].push_back(x);//加入这个
				scc_sum[scc.size()-1].push_back(0);//同步长度 
			}
		}else{
			low[x]=min(low[x],dfn[i.a]);
		}
	}
}
//====================长度快速计算==================== 
long long len(long long x,long long y,long long k){//x和y在同一个环上，属于第k个联通分量 
	if(pos[k][x]>pos[k][y])swap(x,y);//在链上保证x<y 
	if(x==y)return 0;//一样直接退没有距离 
	//前缀和统计 
	return min(scc_sum[k][pos[k][y]]-scc_sum[k][pos[k][x]],//直接走 
	scc_sum[k][scc[k].size()-1]-scc_sum[k][pos[k][y]]+scc_sum[k][pos[k][x]]);//绕一圈
	//在这里多看看，很重要！！ 
}
//====================初始化圆方树==================== 
void init(long long x,long long fa){//x当前 fa父节点 
	dep[x]=dep[fa]+1;//深度计算 
	f[x][0]=fa;//父节点 
	for(long long i=1;i<=20;i++){//正常算 
		f[x][i]=f[f[x][i-1]][i-1];
	}
	if(x<=n&&f[x][1]!=0){//我们保证当前是圆点并且可以往上跳 
		s[x][1]=len(f[x][1],x,f[x][0]-n-1);//长度计算，封装神力 记住是从1开始至少跳到往上的下一个圆点 
		for(long long i=2;i<=20;i++){//正常的倍增 
			s[x][i]=s[x][i-1]+s[f[x][i-1]][i-1];
		}
	}
	for(long long i:g[x]){
		if(i==fa)continue;
		init(i,x);
	}
}
long long lca(long long x,long long y){//特殊lca 
	if(dep[x]<dep[y])swap(x,y);//标准 
	long long cnt=0; 
	for(long long i=20;i>=1;i--){//少跳一个保证持续停留在圆点 
		if(dep[f[x][i]]>=dep[y]){
			cnt+=s[x][i];
			x=f[x][i];
		}
	}
	if(x==y)return cnt;//相等直接结束（删了也能过玄学） 
	for(long long i=20;i>=1;i--){//少跳一个保证持续停留在圆点  
		if(f[x][i]!=f[y][i]){
			cnt+=s[x][i];
			cnt+=s[y][i];
			x=f[x][i],y=f[y][i];
		}
	}
	if(f[x][0]==f[y][0]){//父节点就一样且当前一定在圆点所以父节点是方点，代表在同一环上 
		cnt+=len(x,y,f[x][0]-n-1);
	}else{//刚好再往上两步就是圆点，为什么不是一步？因为我们再走一步就方点，不符合条件 
		cnt+=s[x][1]+s[y][1];
	}
	return cnt;
}
int main(){
	cin>>n>>m>>q;//输入 
	for(long long i=0,a,b,c;i<m;i++){ 
		cin>>a>>b>>c;
		v[a].push_back({b,c});
		v[b].push_back({a,c});//双向边 
	}
	tarjan(1);
	for(long long i=0;i<scc.size();i++){
		for(auto &j:scc[i]){//建立圆方树 
			g[j].push_back(i+n+1);//定义方点为联通分量编号加n加1 
			g[i+n+1].push_back(j);
		}//scc[i].size()-1最后一个的编号 
    //问题来了，为什么scc存的一定是完整连续的环
    //很简单，因为我们的scc来源于栈，而且栈入栈一定是连续的环，出栈也一定是连续的
		for(auto &k:v[scc[i][scc[i].size()-1]]){//初始化环的头和尾 
			if(k.a==scc[i][0])scc_sum[i][0]=k.b;//记录到环的第一个上，表示首尾相接 
		}
		for(long long j=1;j<scc[i].size();j++){//跳过第一个跟上一个连 
			pos[i][scc[i][j]]=j;//记录所属第i个联通分量，在环上的位置 
			for(auto &k:v[scc[i][j]]){//枚举边查找上一个的边权 
				if(k.a==scc[i][j-1])scc_sum[i][j]=scc_sum[i][j-1]+k.b;//统计与上一个连 
			}
		}
	}
	init(n+1,0);//初始化倍增 
	for(long long i=0,a,b;i<q;i++){
		cin>>a>>b;
		cout<<lca(a,b)<<"\n";//直接查询 
	}
	return 0;
}
```
