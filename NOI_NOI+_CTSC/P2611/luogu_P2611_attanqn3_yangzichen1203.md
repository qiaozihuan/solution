数据结构好题。

设矩形为 $n$ 行 $m$ 列，共 $k$ 个点。

我们发现正难则反，总矩形数为 $\frac{n(n+1)}{2}\frac{m(m+1)}{2}$，考虑计算一共有多少个空矩形。

很自然地，我们想到用扫描线的思想，从上到下进行统计，这时候我们又发现从下到上的贡献不好统计，我们就计算从上到下有多少个前缀包含至少 $1$ 个点。

我们发现如果横坐标相同，只有最底下的那个点是有用的。考虑这个点，由于左右方向不相干，其横坐标贡献为它左侧最多延伸的长度和它左侧最多延伸的长度之积。所有我们就需要一种能带修维护每个点两侧单调性信息的数据结构。

我们发现如果不带修，则笛卡尔树可以满足要求。从笛卡尔树出发，我们发现 Treap 它即可以满足笛卡尔树的要求，又可以进行修改。

每次修改时把待修改的节点拎出来，然后修改完后更新一下子树信息。而查询时只用查询 $[1,n]$ 的信息即可。

然后我们来分析一下这个做法的时间复杂度：因为数据保证随机生成，所以笛卡尔树的树高期望为 $\log n$，总复杂度即为 $O(k\log k+(m+k)\log m)$。

空间复杂度是优秀的 $O(m+k)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 40005
#define MAXK 100005
int n,m,k;
struct Node{
	int x,y;
}t[MAXK];
bool cmp(Node a,Node b){
	return a.x<b.x;
}
int rt,cnt=0;
struct tree{
	int ls,rs,val,sz,pri;
	long long ans;
}tr[MAXK];
int New(int x,int y){
	cnt++;
	tr[cnt].sz=1;
	tr[cnt].val=x;
	tr[cnt].pri=tr[cnt].ans=y;
	return cnt;
}
void Update(int c){
	tr[c].sz=tr[tr[c].ls].sz+tr[tr[c].rs].sz+1;
	tr[c].ans=tr[tr[c].ls].ans+tr[tr[c].rs].ans
	+1ll*(tr[tr[c].ls].sz+1)*(tr[tr[c].rs].sz+1)*tr[c].pri;
}
int Merge(int x,int y){
	if(!x) return y;
	if(!y) return x;
	if(tr[x].pri>tr[y].pri){
		tr[x].rs=Merge(tr[x].rs,y);
		Update(x);
		return x;
	}else{
		tr[y].ls=Merge(x,tr[y].ls);
		Update(y);
		return y;
	}
}
void Split(int c,int k,int &x,int &y){
	if(!c){
		x=y=0;
		return ;
	}
	if(k>=tr[c].val){
		x=c;
		Split(tr[c].rs,k,tr[c].rs,y);
	}else{
		y=c;
		Split(tr[c].ls,k,x,tr[c].ls);
	}
	Update(c);
}
int Build(int l,int r){
	if(l==r) return New(l,0);
	int mid=(l+r)/2;
	return Merge(Build(l,mid),Build(mid+1,r));
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	For(i,1,k){
		cin>>t[i].x>>t[i].y;
	}
	sort(t+1,t+k+1,cmp);
	rt=Build(1,m);
	int pos=1;
	long long ans=1ll*n*(n+1)/2*m*(m+1)/2;
	For(i,1,n){
		while(pos<=k&&t[pos].x==i){
			int a,b,c;
			Split(rt,t[pos].y-1,a,b);
			Split(b,t[pos].y,b,c);
			tr[b].pri=tr[b].ans=t[pos].x;
			rt=Merge(Merge(a,b),c);
			pos++;
		}
		ans-=(1ll*i*m*(m+1)/2-tr[rt].ans);
	}
	cout<<ans<<endl;
	return 0;
}
```
