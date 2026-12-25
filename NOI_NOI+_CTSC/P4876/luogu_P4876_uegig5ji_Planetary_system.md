## 题面解释：
找到平面内一个点，使与其曼哈顿距离 $\le k$ 的点点权之和最大。
## 思路分析：
首先，曼哈顿距离 $\le k$，即在坐标系中倾斜 $\frac{\pi}{4}$ 的边长为 $\sqrt{2}\times k$ 的正方形，这并不好维护，所以我们将坐标系顺时针旋转 $\frac{\pi}{4}$ 并缩小 $\sqrt{2}$ 倍，即将 $(x,y)$ 变为 $(x+y,x-y)$。

这时，我们就得到了一个边长为 $2\times k$ 的正方形框住点权之和最大的边，做法参考 [P1502 窗口的星星](https://www.luogu.com.cn/problem/P1502)，运用扫描线和线段树解决此问题。

如果你是从 [P1502 窗口的星星](https://www.luogu.com.cn/problem/P1502) 过来的，你需要注意：

- 先输入点权后输入坐标。
- 本题包含边界。
- 注意数组范围和空间大小。

具体地，将点转化成 $2k\times2k$ 的正方形，在正方形上增加点权的权值，再求平面内最大点权。把一个正方形转化成两条平行的边（竖边），按横坐标排序后纵坐标离散化，线段树维护区间加全局最大值即可。
## AC Code：
关于我的离散化写法单纯是利用 luogu 评测机性能偷懒，不建议学习。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e6+10;
int tr[N],tag[N];
#define ls (p<<1)
#define rs (p<<1|1)
void push_up(int p){
	tr[p]=max(tr[ls],tr[rs]);
}
void push_down(int p){
	int w=tag[p];tag[p]=0;
	tag[ls]+=w,tr[ls]+=w;
	tag[rs]+=w,tr[rs]+=w;
}
void upd(int p,int l,int r,int L,int R,int w){
	if(L<=l&&r<=R){tr[p]+=w;tag[p]+=w;return;}
	if(tag[p])push_down(p);
	int mid=l+r>>1;
	if(L<=mid)upd(ls,l,mid,L,R,w);
	if(mid<R)upd(rs,mid+1,r,L,R,w);
	push_up(p);
}
struct Node{int x,l,r,w;};
bool operator<(Node p,Node q){
	return{p.x^q.x?p.x>q.x:p.w<q.w};
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int n,k,m=0;
	cin>>n>>k;
	int w=2*k,h=2*k;
	priority_queue<Node>q;
	set<int>s;map<int,int>mp;
	for(int i=1,X,Y,x,y,l;i<=n;i++)
		cin>>l>>X>>Y,x=X+Y,y=X-Y,
		s.insert(y),s.insert(y+h),
		q.push({x,y,y+h,l}),
		q.push({x+w,y,y+h,-l});
	for(int x:s)mp[x]=++m;
	memset(tr,0,sizeof(tr));
	memset(tag,0,sizeof(tag));
	int ans=0;
	while(!q.empty()){
		Node o=q.top();q.pop();
		int x=o.x,l=mp[o.l],r=mp[o.r],w=o.w;
		upd(1,1,m,l,r,w);
		ans=max(ans,tr[1]);
	}
	cout<<ans;
    return 0;
}
```
完结撒花！！！
