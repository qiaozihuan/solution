阴间题。

这个题目想到怎么做完全不难，就是这个实现有点太阴间了。

一个很显然的结论：某一个分别以 $(a,b),(c,d)$ 为左上角，右下角的矩阵的和为：

$$\begin{aligned} (X_c-X_{a-1})(Y_d-Y_{b-1})\end{aligned}$$

其中 $X$ 为 $A$ 数组的前缀和，$Y$ 为 $B$ 数组的前缀和。

所以问题转换为求前 $k$ 大的上面那个式子。

拆一下自然地想到分别求前 $k$ 大的 $X_c-X_{a-1}$ 和 前 $k$ 大的 $Y_d-Y_{b-1}$，视作两个独立数组 $c$ 和 $d$，那么按照贪心从最大状态开始扩展乘积即可。

那么这是一个很典型的前 $k$ 大连续子段和问题，使用区间分裂的技巧即可做到 $O(n\log n)$ 求出。

::::info[具体如何实现区间分裂]
首先对于每个 $i$，我们把 $i$ 前面最小的 $X_j$ 拿出来，然后把 $X_i-X_j$ 扔到一个优先队列按其从大到小排序。用 ST 表可以简单实现。

然后我们把最优解区间按 $j$ 分成两半。下一次找的时候就在这个最优解区间里找最小值扔到优先队列按权值大小来排。

排到第 $k$ 个的时候直接退出即可。正确性很显然，因为第一次是找的最大的那个，以后每次都是在最大值的基础上减小一些然后扔进去动态排序，那么优先队列整出来的前 $k$ 个就是前 $k$ 大。

来看一个例子：

比如当前 $i=5$，那么我初始最优解区间就是 $[0,i-1]$ 也就是 $[0,4]$。

假设我在 $2$ 这个地方取到了最小的 $X$ 值，那么我就要把 $X_5-X_2$ 扔到优先队列里，再记录一下 $5$ 这个位置。然后把原先的 $[0,4]$ 按 $2$ 分成 $[0,1]$ 和 $[3,4]$ 两个区间。

下一次取出来的时候就直接在 $[0,1]$ 这个区间找一个最小值，然后再把 $X_5-X_j$ 扔优先队列里接着排序即可。

时间复杂度是 $O(n\log n+k\log n)$ 的。

如果还是不懂，建议去做一下[超级钢琴](https://www.luogu.com.cn/problem/P2048)这个题以后再来挑战本题。
::::

但是你注意到有负数，而两个负数相乘是正数，也就是说假设我有两个 $-10^{9}$ 和两个 $2$，那么最大肯定是那两个负数相乘。

所以你还要把前 $k$ 小的也求出来并进行相乘，和前 $k$ 大的结果再搓到一起求第 $k$ 大即可。

但是我们发现如果前 $k$ 大的数字和前 $k$ 小的数字重合答案就会出错，此时我们直接舍弃前面所有做法，暴力求答案即可，因为若有重合则代表 $n$ 比较小。

时间复杂度 $O(n\log n+k\log k)$ 左右。常数较大。

笔者实现较为复杂，建议读者根据上述思路自行实现。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2e5+10;
int stmx[N][17],stmi[N][17],n,LG[N],cnt=0,a[N],b[N];
int pmx[N][17],pmi[N][17];
int k,C,D,E1,E2,F;
struct node{
	int l,r,val,id;
};
struct node2{
	int l,r,val,id;
};
bool operator < (const node &x,const node &y){
	return x.val<y.val;
}
bool operator < (const node2 &x,const node2 &y){
	return x.val>y.val;
}
struct edge{
	int x,y,val;
};
bool operator < (const edge &x,const edge &y){
	return x.val<y.val;
}
vector<int> vec,c,d;
void create(int op){
	for(int i=0;i<=n;i++){
		stmx[i][0]=stmi[i][0]=(op==1?a[i]:b[i]);
		pmx[i][0]=pmi[i][0]=i;
		if(i>1)LG[i]=LG[i/2]+1;
	}
	for(int j=1;j<=16;j++){
		for(int i=0;i+(1<<j)<=n+1;i++){
			if(stmx[i+(1<<(j-1))][j-1]>stmx[i][j-1])pmx[i][j]=pmx[i+(1<<(j-1))][j-1];
			else pmx[i][j]=pmx[i][j-1];
			if(stmi[i+(1<<(j-1))][j-1]<stmi[i][j-1])pmi[i][j]=pmi[i+(1<<(j-1))][j-1];
			else pmi[i][j]=pmi[i][j-1];
			stmx[i][j]=max(stmx[i+(1<<(j-1))][j-1],stmx[i][j-1]);
			stmi[i][j]=min(stmi[i+(1<<(j-1))][j-1],stmi[i][j-1]);
		}
	}
}
int askmin(int l,int r){
	int k=LG[r-l+1];
	return min(stmi[l][k],stmi[r-(1<<k)+1][k]);
}
int askmax(int l,int r){
	int k=LG[r-l+1];
	return max(stmx[l][k],stmx[r-(1<<k)+1][k]);
}
int maxpos(int l,int r){
	int k=LG[r-l+1];
	if(stmx[l][k]>=stmx[r-(1<<k)+1][k])return pmx[l][k];
	else return pmx[r-(1<<k)+1][k];
}
int minpos(int l,int r){
	int k=LG[r-l+1];
	if(stmi[l][k]<=stmi[r-(1<<k)+1][k])return pmi[l][k];
	else return pmi[r-(1<<k)+1][k];
}
vector<int> getmx(int op){
	create(op);
	priority_queue<node> q;
	for(int i=1;i<=n;i++){
		int l=0,r=i-1;
		int minn=askmin(l,r);
		int val=(op==1?a[i]:b[i])-minn;
		q.push({l,r,val,i});
	}
	vector<int> res;
	for(int step=0;step<k && !q.empty();step++){
		node cur=q.top();q.pop();
		res.push_back(cur.val);
		int l=cur.l,r=cur.r,id=cur.id;
		if(l>r)continue;
		int pos=minpos(l,r);
		if(l<=pos-1){
			int mn=askmin(l,pos-1);
			q.push({l,pos-1,(op==1?a[id]:b[id])-mn,id});
		}
		if(pos+1<=r){
			int mn=askmin(pos+1,r);
			q.push({pos+1,r,(op==1?a[id]:b[id])-mn,id});
		}
	}
	while(!q.empty())q.pop();
	return res;
}
vector<int> getmi(int op){
	create(op);
	priority_queue<node2> q;
	for(int i=1;i<=n;i++){
		int l=0,r=i-1;
		int maxn=askmax(l,r);
		int val=(op==1?a[i]:b[i])-maxn;
		q.push({l,r,val,i});
	}
	vector<int> res;
	for(int step=0;step<k && !q.empty();step++){
		node2 cur=q.top();q.pop();
		res.push_back(cur.val);
		int l=cur.l,r=cur.r,id=cur.id;
		if(l>r)continue;
		int pos=maxpos(l,r);
		if(l<=pos-1){
			int mx=askmax(l,pos-1);
			q.push({l,pos-1,(op==1?a[id]:b[id])-mx,id});
		}
		if(pos+1<=r){
			int mx=askmax(pos+1,r);
			q.push({pos+1,r,(op==1?a[id]:b[id])-mx,id});
		}
	}
	while(!q.empty())q.pop();
	return res;
}
vector<int> cal(const vector<int>& c,const vector<int>& d){
	priority_queue<edge> pq;
	int m=c.size(),n=d.size();
	if(!m||!n)return {};
	for(int i=0;i<m;i++){
		int y=(c[i]>=0?0:n-1);
		pq.push({i,y,c[i]*d[y]});
	}
	vector<int> res;
	for(int step=0;step<k&&!pq.empty();step++){
		edge cur=pq.top();pq.pop();
		res.push_back(cur.val);
		int x=cur.x,y=cur.y;
		if(c[x]>=0){
			if(y+1<n)pq.push({x,y+1,c[x]*d[y+1]});
		}
		else{
			if(y-1>=0)pq.push({x,y-1,c[x]*d[y-1]});
		}
	}
	return res;
}
vector<int> ansvec;
int solve1(){
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
			c.push_back(a[j]-a[i-1]);
			d.push_back(b[j]-b[i-1]);
		}
	} 
	priority_queue<edge> q;
	sort(d.begin(),d.end());
	reverse(d.begin(),d.end());
	int m=d.size();
	for(int i=0;i<m;i++){
		if(c[i]>=0)q.push({i,0,c[i]*d[0]});
		else q.push({i,m-1,c[i]*d[m-1]});
	}
	int ansval=0;
	for(int i=1;i<=k;i++){
		edge now=q.top();q.pop();
		int x=now.x,y=now.y;
		if(i==k)ansval=now.val;
		if(c[x]>=0&&y+1<m)q.push({x,y+1,c[x]*d[y+1]});
		else if(c[x]<0&&y-1>=0)q.push({x,y-1,c[x]*d[y-1]});	
	}
	c.clear();d.clear();
	return ansval;
}
void addvec(const vector<int>& vec){
	for(auto x:vec)ansvec.push_back(x);
}
vector<int> amx,bmx,ami,bmi;
int solve2(){
	ansvec.clear();
	amx=getmx(1);ami=getmi(1);
	bmx=getmx(2);bmi=getmi(2);
	vector<int> c(ami.rbegin(),ami.rend());
	vector<int> d(bmi.rbegin(),bmi.rend());
	addvec(cal(amx,bmx));
	addvec(cal(c,d));
	addvec(cal(amx,d));
	addvec(cal(c,bmx));
	priority_queue<edge> pq;
	for(auto v:ansvec)pq.push({0,0,v});
	int res=0;
	for(int i=1;i<=k;i++){
		edge cur=pq.top();pq.pop();
		if(i==k)res=cur.val;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;cin>>T;
	for(int t=1;t<=T;t++){
		cin>>n>>k>>a[1]>>b[1]>>C>>D>>E1>>E2>>F;
		int ox=a[1],oy=b[1];
		int p1=0,p2=0;
		for(int i=2;i<=n;i++){
			int nx=(C*ox+D*oy+E1)%F;
			int ny=(D*ox+C*oy+E2)%F;
			int np1=(C*p1+D*p2+E1)%2;
			int np2=(D*p1+C*p2+E2)%2;
			ox=nx;oy=ny;
			p1=np1;p2=np2;
			a[i]=(p1?-nx:nx);
			b[i]=(p2?-ny:ny);
		}
		for(int i=1;i<=n;i++){
			a[i]+=a[i-1];
			b[i]+=b[i-1];
		}
		int ans;
		if(n<=1000)ans=solve1();
		else ans=solve2();
		cout<<"Case #"<<t<<": "<<ans<<"\n";
	}
	return 0;
}
```


::::
