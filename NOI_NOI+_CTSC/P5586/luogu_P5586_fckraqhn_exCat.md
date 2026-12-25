根据操作可以得知是基本数据结构练习题，然后区间翻转操作可知是平衡树 。

操作一，平衡树节点维护子树和，询问时分裂出区间 $[l,r]$ 输出根节点维护的子树和。

操作二，平衡树区间推平操作，维护一个标记即可。区间推平操作需注意赋初值，在可以推平为 $0$ 时千万不能用 $0$ 做初值。

操作三，区间加，同样维护一个标记即可。注意标记与标记之间的关系，区间推平标记会覆盖区间加。

操作四，区间复制操作。首先肯定是分裂出 $[l_1,r_1]$ 和  $[l_2,r_2]$ 两个区间，将 $[l_1,r_1]$ 的区间复制一份，代替 $[l_2,r_2]$ 合并回去即可 。考虑一定是新复制一份，如果直接两个位置用同一个子树，修改其中一个区间会导致另一个区间随之修改。又因为复制操作不可能直接遍历子树，只能复制根节点，又因为有其他修改操作，所以相当于要历史版本上的信息，所以考虑可持久化平衡树。

操作五，区间交换。分裂出区间直接交换。

操作六，区间翻转。打标记交换左右儿子。

但是这道题有卡空间，所以我们考虑定期重构（当节点大于一个阈值时，前序遍历一遍获得当前数组，然后线性构建出新树即可）。

可持久化平衡树的时间复杂度可能是 $O(n\log^2n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=3e5+10,M=4e6+10,mod=1e9+7; 
struct node
{
	int sum,siz,tag,tag1,tag2,ls,rs,val;//注意tag的定义  
}sh[M];
int n,m,rt,cnt,tot,a[N],lasans;

int newd(int x)
{
	int nd=++cnt;
	sh[nd]=(node){x,1,-1,0,0,0,0,x};
	return nd;
}
int copy(int x)
{
	int nd=newd(0);
	sh[nd]=sh[x];
	return nd;
}
void pushup(int x)
{
	sh[x].sum=((sh[sh[x].ls].sum+sh[sh[x].rs].sum)%mod+sh[x].val)%mod;
	sh[x].siz=(sh[sh[x].ls].siz+sh[sh[x].rs].siz)%mod+1;
}
void pd(int x,int tag,int tag1,int tag2)
{
	if(tag>=0)sh[x].sum=1ll*sh[x].siz*tag%mod,sh[x].val=sh[x].tag=tag,sh[x].tag1=0;
	if(tag1)sh[x].sum=(sh[x].sum+1ll*sh[x].siz*tag1%mod)%mod,sh[x].val=(sh[x].val+tag1)%mod,sh[x].tag1=(sh[x].tag1+tag1)%mod;
	if(tag2)swap(sh[x].ls,sh[x].rs),sh[x].tag2^=tag2;
	return ;
} 
void pushdown(int x)
{
	if(sh[x].tag==-1&&sh[x].tag1==0&&sh[x].tag2==0)return;
	if(sh[x].ls)
	{
		int nd=copy(sh[x].ls);
		pd(nd,sh[x].tag,sh[x].tag1,sh[x].tag2);
		sh[x].ls=nd;
	}
	if(sh[x].rs)
	{
		int nd=copy(sh[x].rs);
		pd(nd,sh[x].tag,sh[x].tag1,sh[x].tag2);
		sh[x].rs=nd;
	}
	sh[x].tag=-1,sh[x].tag1=sh[x].tag2=0;
	return ; 
}
int build(int l,int r)
{
	if(l>r)return 0;
	int mid=(l+r)>>1;int x=newd(a[mid]);
	sh[x].ls=build(l,mid-1);sh[x].rs=build(mid+1,r);//不是线段树啊 
	pushup(x);
	return x;
}
void dfs(int x)//前序遍历 
{
	pushdown(x);
	if(sh[x].ls)dfs(sh[x].ls);
	a[++tot]=sh[x].val;
	if(sh[x].rs)dfs(sh[x].rs); 
}
int merge(int x,int y) 
{
	if(!x||!y)return x+y;
	int yz=rand()%(sh[x].siz+sh[y].siz); 
	if(sh[x].siz>yz)
	{
		pushdown(x);
		sh[x].rs=merge(sh[x].rs,y);
		pushup(x);
		return x;
	} 
	else
	{
		pushdown(y);
		sh[y].ls=merge(x,sh[y].ls);
		pushup(y);
		return y;
	}
}
void spilt(int &x,int &y,int now,int k)
{
	if(!now)
	{
		x=y=0;
		return ;	
	}
	pushdown(now); 
	//cout<<now<<"  ";
	if(sh[sh[now].ls].siz<k)
	{
		x=copy(now);
		spilt(sh[x].rs,y,sh[now].rs,k-sh[sh[now].ls].siz-1);
		pushup(x);
	}
	else
	{
		y=copy(now);
		spilt(x,sh[y].ls,sh[now].ls,k);
		pushup(y);
	}
}
int main()
{
	//freopen("P5586_1.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	srand(time(0));
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	rt=build(1,n);//先建树 
	for(int i=1;i<=m;i++)
	{
		int op,l1,r1,l2,r2,v,w,x,y,z;cin>>op>>l1>>r1;l1^=lasans;r1^=lasans; 
		if(op==1)
		{
			spilt(y,z,rt,r1);
			spilt(x,y,y,l1-1);//分裂出区间 
			cout<<sh[y].sum<<'\n';
			lasans=sh[y].sum;
			rt=merge(merge(x,y),z);
		}
		if(op==2)
		{
			cin>>l2;l2^=lasans;
			spilt(y,z,rt,r1);
			spilt(x,y,y,l1-1);//分裂出区间 
			sh[y].tag=l2,sh[y].tag1=0,sh[y].sum=1ll*l2*(r1-l1+1)%mod,sh[y].val=l2;
			rt=merge(merge(x,y),z);
		}
		if(op==3)
		{
			cin>>l2;l2^=lasans;
			spilt(y,z,rt,r1);
			spilt(x,y,y,l1-1);//分裂出区间 
			sh[y].tag1=(sh[y].tag1+l2)%mod,sh[y].sum=(sh[y].sum+1ll*l2*(r1-l1+1)%mod)%mod,sh[y].val=(sh[y].val+l2)%mod;
			rt=merge(merge(x,y),z);
		}
		if(op==4)
		{
			cin>>l2>>r2;l2^=lasans;r2^=lasans;
			if(l1<l2)
			{
				spilt(v,w,rt,l1-1);
				spilt(w,x,w,r1-l1+1);
				spilt(x,y,x,l2-r1-1);
				spilt(y,z,y,r2-l2+1);//注意是按位置分裂 
				//cout<<sh[v].siz<<"  "<<sh[w].siz<<" "<<sh[x].siz<<"  "<<sh[y].siz<<" "<<sh[z].siz<<'\n';
				int nd=copy(w);
				rt=merge(merge(merge(merge(v,w),x),nd),z);
			}
			else
			{
				spilt(v,w,rt,l2-1);
				spilt(w,x,w,r2-l2+1);
				spilt(x,y,x,l1-r2-1);
				spilt(y,z,y,r1-l1+1);//注意是按位置分裂 
				int nd=copy(y);
				rt=merge(merge(merge(merge(v,nd),x),y),z);
			}//序号不一定单增，分类讨论。 
		}
		if(op==5)
		{
			cin>>l2>>r2;l2^=lasans;r2^=lasans;
			if(l1>l2)swap(l1,l2),swap(r1,r2);
			spilt(v,w,rt,l1-1);
			spilt(w,x,w,r1-l1+1);
			spilt(x,y,x,l2-r1-1);
			spilt(y,z,y,r2-l2+1);
			rt=merge(merge(merge(merge(v,y),x),w),z);
		}
		if(op==6)
		{
			spilt(y,z,rt,r1);
			spilt(x,y,y,l1-1);//分裂出区间 
			sh[y].tag2^=1;swap(sh[y].ls,sh[y].rs); 
			rt=merge(merge(x,y),z);
		} 
		if(cnt>=3600000)//节点数过多，需要重构 
		{
			tot=0;
			dfs(rt);
			rt=cnt=0;
			rt=build(1,n); 
		}
	}
	tot=0;
	dfs(rt);
	for(int i=1;i<=n;i++)cout<<a[i]<<" ";
	cout<<'\n';
	return 0; 
}
```
