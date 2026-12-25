## 前言

发现这道题的题解大部分都是使用的 CDQ + BIT + 单调栈上二分，而且似乎没有人写单 $\log$ 做法，这里我给大家介绍一种单 $\log$ 的做法。

想要看优化的可以跳过前面的分析部分。

## 题意简述

平面上有 $n$ 个点，问有多少对点 $(A,B)$ 满足 $A$ 在 $B$ 的左下方，且以这两点为顶点构成的 四边分别与坐标轴平行的 矩形不包含除这两点以外的任意一点。

## 解题思路

本题是对于平面中的点两两之间配对，考虑使用 CDQ 分治。先在 CDQ 分治前以 $x$ 为关键字排序，分治时左右区间分别按以$y$ 为关键字排序。

令矩形左下角的点为 $L$，右上角的点为 $R$，则对于单次 CDQ，我们只需要考虑 $L.x\le mid.x$ 而 $R.x\gt mid.x$ 的矩形，此时限制可以看成矩形的左半部分没有包含其他点和右半部分没有包含其他点。

对于一个确定的 $R$，要保证矩形的右半部分没有其余点，我们可以在右半平面向下寻找到第一个 $x$ 小于 $R.x$ 的点的 $y$ 值，称为 $y_{low}$，则 $L$ 的 $y$ 值必须大于 $y_{low}$。由于我们已经以 $y$ 为关键字对右半区间排过序了，我们只需要按顺序把每一个点丢进 $x$ 单调上升的单调栈，在弹栈完成、入栈之前的栈顶就是对应的 $y_{low}$。

此时 $R$ 已经确定，我们需要在 $y_{low}$ 到 $R.y$ 之间的左半区间找到所有合适的 $L$，不难发现这也可以用单调栈维护，只需要把 $y$ 符合条件的左半区间点丢进一个 $x$ 单调下降的单调栈，最后栈的大小就是符合条件的 $L$ 数量。

不过我们不需要对于每一个 $R$ 都重新将左半区间的点丢进单调栈，如果我们同时按 $y$ 从小到大枚举所有点，对于一个 $R$，我们求的是一段左半区间的后缀的单调栈。由于左栈本身就是按 $y$ 递增的，所以在它上面的一个后缀仍然是合法的一段单调栈，因此只需要二分找到分界位置即可。

> 时间复杂度 $\mathcal O(n \log^2 n)$

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=200005;
struct Point{
	int x,y;
}p[N],tmp[N];
int n,ans,top1,top2,stk1[N],stk2[N];
void CDQ(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1,i=mid+1,j=l,k;
	CDQ(l,mid),CDQ(mid+1,r);
	top1=0,top2=0;
	while(i<=r){
		while(j<=mid&&p[j].y<=p[i].y){
			while(top1&&p[stk1[top1]].x<p[j].x) top1--;
			stk1[++top1]=j;
			j++;
		}
		while(top2&&p[stk2[top2]].x>=p[i].x) top2--;
		if(!top2) ans+=top1;
		else{
			int t=lower_bound(stk1+1,stk1+1+top1,stk2[top2],[](int A,int B){
				if(p[A].y==p[B].y) return p[A].x>p[B].x;
				return p[A].y<p[B].y;
			})-stk1;
			ans+=top1-t+1;
		}
		stk2[++top2]=i;
		i++;
	}
	i=l,j=mid+1,k=l;
	while(i<=mid||j<=r){
		while(i<=mid&&(j>r||p[i].y<p[j].y||(p[i].y==p[j].y&&p[i].x>p[j].x))){
			tmp[k++]=p[i++];
		}
		if(j<=r) tmp[k++]=p[j++];
	}
	for(int t=l;t<=r;t++){
		p[t]=tmp[t];
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>p[i].x>>p[i].y;
	}
	sort(p+1,p+1+n,[](Point A,Point B){
		if(A.x==B.x) return A.y<B.y;
		return A.x<B.x;
	});
	CDQ(1,n);
	cout<<ans;
} 
```
::::

## 优化

发现双 $\log$ 的做法复杂度瓶颈在于二分，有没有什么办法可以去掉二分呢？一个很自然的想法是，后缀的长度可以看成总长度减去前缀的长度，对于每一个右半区间的点，维护一个 $cur$，表示当前的左半点单调栈的栈顶。如果每次只向栈内加入元素，则 $y_{low}$ 的 $cur$ 就是左栈中最后一个 $y<y_{low}$ 的元素，也即当前 $R$ 所要去掉的前缀的结束位置。而对于栈内的元素，维护 $dis$ 表示加入该元素时栈的大小，所以 $R$ 的答案就是 当前栈的大小 - $dis[y_{low}\text{对应的}cur]$。

不过这个想法显然不正确，因为单调栈还可以弹栈，如果直接减掉 $cur$ 的 $dis$，可能会导致减去已经弹出的点，使答案偏小。但我们实际上可以不把弹栈看成删除栈顶，而是把栈顶元素和其下面的元素合并成一个，这可以用并查集实现。对于一个集合，存储一个 $top$ 表示还在栈内的元素，则 $R$ 所对应的答案即为  当前栈的大小 - $dis[top[y_{low} \text{对应的} cur \text{所在的集合}]]$。

> 时间复杂度 $O(n\log n\cdot\alpha(n))\approx O(n\log n)$

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=200005;
struct Point{
	int x,y;
}p[N],tmp[N];
int n,top1,top2,fa[N],dis[N],top[N],dep[N],cur[N],stk1[N],stk2[N];
long long ans;
int Findf(int x){
	if(fa[x]==x) return x;
	return fa[x]=Findf(fa[x]);
}
inline void Merge(int x,int y){
	int fx=Findf(x),fy=Findf(y);
	if(fx==fy) return;
	if(dep[fx]>dep[fy]){
		dep[fx]=max(dep[fx],dep[fy]+1);
		top[fx]=top[fy];
		fa[fy]=fx;
	}else{
		dep[fy]=max(dep[fy],dep[fx]+1);
		fa[fx]=fy;
	}
}
void CDQ(int l,int r){
	if(l==r) return;
	int mid=(l+r)>>1,i=mid+1,j=l,k;
	CDQ(l,mid),CDQ(mid+1,r);
	top1=0,top2=0;
	for(k=l;k<=mid;k++) fa[k]=k,dep[k]=1,top[k]=k;
	fa[0]=dep[0]=top[0]=stk1[0]=dis[0]=cur[0]=0;
	while(i<=r){
		while(j<=mid&&p[j].y<p[i].y){
			while(top1&&p[stk1[top1]].x<p[j].x){
				Merge(stk1[top1],stk1[top1-1]);
				top1--;
			}
			stk1[++top1]=j;
			dis[j]=top1;
			j++;
		}
		while(top2&&p[stk2[top2]].x>=p[i].x) top2--;
		ans+=top1-dis[top[Findf(cur[top2])]];
		cur[++top2]=stk1[top1];
		stk2[top2]=i;
		i++;
	}
	i=l,j=mid+1,k=l;
	while(i<=mid||j<=r){
		while(i<=mid&&(j>r||p[i].y<p[j].y)){
			tmp[k++]=p[i++];
		}
		if(j<=r) tmp[k++]=p[j++];
	}
	for(k=l;k<=r;k++){
		p[k]=tmp[k];
	}
}
inline void read(int &x){
	int c,f=1;
	while((c=getchar())<'0'||c>'9') if(c=='-') f=-1;
	for(x=c^48;(c=getchar())>='0'&&c<='9';x=(x<<3)+(x<<1)+(c^48));
    x*=f;
}
inline void write(long long x){
	if(x<0) putchar('-'),x=-x;
	x<10?putchar(x|48):(write(x/10),putchar(x%10|48));
}
signed main(){
	read(n);
	for(int i=1;i<=n;i++){
		read(p[i].x),read(p[i].y);
	}
	sort(p+1,p+1+n,[](Point A,Point B){
		return A.x<B.x;
	});
	CDQ(1,n);
	write(ans);
} 
```
