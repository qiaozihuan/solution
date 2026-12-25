# 做法
首先 CDQ 分治是肯定可做的，但是因为本人只会 K-D tree 求最近最远点对，而且还可以支持动态加点，所以这里介绍 K-D tree 做法。  
K-D tree 做法偏向于树上 A*，目前而言好像无法证明时间复杂度，但是实际使用中非常优秀，首先只考虑最近点对，因为最远点对可以同理得到，那么首先添加点的操作可以类比模板，使用二进制分组，那么对于找到最近的点，考虑每一颗 K-D tree，从根节点开始递归，每次经过一个节点就更新最短距离，因为对于每一个节点都是维护的一个矩阵，所以考虑现在这个点距离他的左儿子多远，距离右儿子多远，然后先走近的，再走远的，如果某一个时刻，他的答案比到这个节点的子树最近的距离都更优了，显然就不需要走到这个节点了，这种剪枝可以很轻松的通过。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<cmath>
#define ll long long
#define endl '\n'

using namespace std;
const int N=2e5+9;
int root[49],n,q,ans;

inline void getmx(int &x,int y){x=max(x,y);}
inline void getmn(int &x,int y){x=min(x,y);}
inline int dist(int x,int y,int xx,int yy){
	return abs(x-xx)+abs(y-yy);
}

struct node{
	int lson,rson;
	int p[2],mx[2],mn[2];
}tr[N];
struct KDT{
	int idx,cnt,temp[N];
	
	inline void newnode(int x,int y){
		++idx;cnt=0;
		temp[++cnt]=idx;
		tr[idx].p[0]=x;tr[idx].p[1]=y;
		for(int i=0;i<=1;i++){
			tr[idx].mx[i]=tr[idx].p[i];
			tr[idx].mn[i]=tr[idx].p[i];
		}
	}
	inline void pushup(int id){
		for(int i=0;i<=1;i++){
			tr[id].mx[i]=tr[id].p[i];
			tr[id].mn[i]=tr[id].p[i];
		}
		int ls=tr[id].lson,rs=tr[id].rson;
		for(int i=0;i<2;i++){
			if(ls) getmx(tr[id].mx[i],tr[ls].mx[i]);
			if(rs) getmx(tr[id].mx[i],tr[rs].mx[i]);
			if(ls) getmn(tr[id].mn[i],tr[ls].mn[i]);
			if(rs) getmn(tr[id].mn[i],tr[rs].mn[i]);
		}
	}
	inline int getdis(int x,int y,int id){
		int xdis=0,ydis=0;
		if(x<tr[id].mn[0] || x>tr[id].mx[0]){
			xdis=abs(x-tr[id].mn[0]);
			getmn(xdis,abs(x-tr[id].mx[0]));
		}
		if(y<tr[id].mn[1] || y>tr[id].mx[1]){
			ydis=abs(y-tr[id].mn[1]);
			getmn(ydis,abs(y-tr[id].mx[1]));
		}
		return xdis+ydis;
	}
	inline int maxdis(int x,int y,int id){
		int xdis=0,ydis=0;
		xdis=max(abs(x-tr[id].mx[0]),abs(x-tr[id].mn[0]));
		ydis=max(abs(y-tr[id].mn[1]),abs(y-tr[id].mx[1]));
		return xdis+ydis;
	}
	
	inline void clear(int id){
		temp[++cnt]=id;
		if(tr[id].lson)clear(tr[id].lson);
		if(tr[id].rson)clear(tr[id].rson);
	}
	inline int build(int l,int r,int opt){
		int mid=l+r>>1;
        nth_element(temp+l,temp+mid,temp+r+1,
        [opt](int a,int b){return tr[a].p[opt]<tr[b].p[opt];});
		
		int now=temp[mid];
		if(l<mid){
			tr[now].lson=build(l,mid-1,opt);
		}else tr[now].lson=0;
		if(r>mid){
			tr[now].rson=build(mid+1,r,opt);
		}else tr[now].rson=0;
		
		pushup(now);
		return now;
	}
	inline void querymin(int id,int x,int y){
		getmn(ans,dist(x,y,tr[id].p[0],tr[id].p[1]));
		int lsdis=getdis(x,y,tr[id].lson);
		int rsdis=getdis(x,y,tr[id].rson);
		if(lsdis<rsdis){
			if(lsdis<ans && tr[id].lson)
				querymin(tr[id].lson,x,y);
			if(rsdis<ans && tr[id].rson)
				querymin(tr[id].rson,x,y);
		}else{
			if(rsdis<ans && tr[id].rson)
				querymin(tr[id].rson,x,y);
			if(lsdis<ans && tr[id].lson)
				querymin(tr[id].lson,x,y);
		}
	}
	inline void querymax(int id,int x,int y){
		getmx(ans,dist(x,y,tr[id].p[0],tr[id].p[1]));
		int lsdis=maxdis(x,y,tr[id].lson);
		int rsdis=maxdis(x,y,tr[id].rson);
		
		if(lsdis>rsdis){
			if(lsdis>ans && tr[id].lson)
				querymax(tr[id].lson,x,y);
			if(rsdis>ans && tr[id].rson)
				querymax(tr[id].rson,x,y);
		}else{
			if(rsdis>ans && tr[id].rson)
				querymax(tr[id].rson,x,y);
			if(lsdis>ans && tr[id].lson)
				querymax(tr[id].lson,x,y);
		}
	}

	
	inline void insert(int x,int y){
		newnode(x,y);
		for(int i=1;i<=40;i++){
			if(root[i]){
				clear(root[i]);
				root[i]=0;
			}else{
				root[i]=build(1,cnt,0);
				break;
			}
		}
	}
	
	inline int mindis(int x,int y){
		ans=INT_MAX;
		for(int i=1;i<=40;i++){
			if(root[i]){
				querymin(root[i],x,y);
			}
		}
		return ans;
	}
	inline int maxdis(int x,int y){
		ans=INT_MIN;
		for(int i=1;i<=40;i++){
			if(root[i]){
				querymax(root[i],x,y);
			}
		}
		return ans;
	}
}kdt;

int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);

	cin>>n;
	for(int i=1;i<=n;i++){
		int x,y;
		cin>>x>>y;
		kdt.insert(x,y);
	}
	cin>>q;
	for(int i=1;i<=q;i++){
		int opt,x,y;
		cin>>opt>>x>>y;
		if(opt==0) kdt.insert(x,y);
		else if(opt==1) cout<<kdt.mindis(x,y)<<endl;
		else if(opt==2) cout<<kdt.maxdis(x,y)<<endl;
	}
	
	return 0;
}

```
