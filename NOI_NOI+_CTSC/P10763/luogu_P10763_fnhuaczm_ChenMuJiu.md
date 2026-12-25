好抽象的题目，写了巨久。

## 子任务一，二

我们发现点的数量十分的少，所以我们知道形状的数量极其有限，我们直接分类讨论即可。

我们以 $N=4$ 时的矩形为例。

我们发现，当矩形的宽为奇数的时候，答案为 $0$。

而当矩形的长为偶数时，我们显然可以使用地砖铺满整个教堂，答案为 $m$。

当矩形的长为奇数时，答案就是 $m-1$ ，最后会空出一列不能铺满。

当 $N=5$ 的时候也是矩形，只是有一个点在一条边上，去掉这个点当成 $N=4$ 的情况来即可。

那 $N=6$ 的时候呢？

这里放出几种可能的图形。

![](https://cdn.luogu.com.cn/upload/image_hosting/1chenf0u.png)

显然都可以分割为两个矩形，从左到右求解即可。

注意六个点也可以变成矩形，和 $N=5$ 时同理。

代码过于简单，一堆 if 嵌套，这里不做演示。

## 子任务三

图形与 $N=6$ 的时候基本一致，是一个阶梯状的图形，可以分割为矩形求解。

我们从左到右一点一点判过来就可以了。

但是这个时候，这道题的难点之一就显示出来了。

我们需要对这一堆点做一点预处理，方便我们求解。

这里我们需要做这些处理：找到左下角的点，即 $x$ 坐标等于 $0$,且 $y$ 坐标最小的点作为起点，并且使得所有的点按照顺时针顺序排列；如果有三个及以上的点在一条线段上，我们只保留两个端点。

第一个处理的第一步十分好做，直接遍历一次所有点就可以了。

```c++
for(int i=1;i<=n;i++)
		if(!x[i])
			if(y[i]<miy)
                idx=i,miy=y[i];//idx 表示换了之后的起点
```

然后，我们以找到的这个点作为第一个点，将整个数组平移。

```c++
for(int i=idx;i<=n;i++)xx[i-idx+1]=x[i],yy[i-idx+1]=y[i];//这里 x,y 是原来的数组，xx,yy 是平移后的数组
for(int i=1;i<idx;i++)xx[n-idx+1+i]=x[i],yy[n-idx+1+i]=y[i];
```

如果第一个点和第二个点 $y$ 坐标相同，那么说明点是逆时针给出的，我们再对 $2\sim n$ 的点做一次翻转即可。

```c++
if(yy[1]==yy[2]){
    for(int i=2;i<=n;i++)x[i]=xx[i],y[i]=yy[i];
    for(int i=2;i<=n;i++)xx[i]=x[n+2-i],yy[i]=y[n+2-i];
}
```

现在我们已经完成了第一步，接下来我们完成第二步。

我们先假定第一个点和第二个点为一条边的两个端点，然后从第三个点开始遍历，如果连续三个点的 $x$ 坐标相同，说明这三个点在同一条竖线上，以第三个点的 $y$ 坐标作为端点的 $y$ 坐标即可，如果有连续三个点的 $y$ 坐标相同，说明这三个点在同一条横线上

以第三个点的 $x$ 坐标作为端点的 $y$ 坐标即可，如果都不满足，说明三点不共线，将第三点存入数组即可。

```c++
x[1]=xx[1],y[1]=yy[1];//这里的 xx,yy 和上面的是同一个
x[2]=xx[2],y[2]=yy[2];
for(int i=3;i<=n;i++){
    if(x[cnt]==xx[i]&&x[cnt-1]==xx[i])y[cnt]=yy[i];
    else if(y[cnt]==yy[i]&&y[cnt-1]==yy[i])x[cnt]=xx[i];
    else{
        cnt++;
        x[cnt]=xx[i];
        y[cnt]=yy[i];
    }
}
```

然后我们发现只需要储存竖线和对应的 $x$ 坐标就可以判断答案了，所以我们直接处理即可。

```c++
struct line{
	int l,r,x,tp;
	bool operator <(const line &a)const{return x<a.x;}
}a[N];
```

```c++
for(int i=1;i<=n;i+=2){
    if(y[i]<y[i+1])a[(i+1)>>1]={y[i],y[i+1],x[i]};
    else a[(i+1)>>1]={y[i+1],y[i],x[i]};
}
```

最后判断答案。

```c++
sort(a+1,a+cnt+1);
if((a[1].r-a[1].l)&1){
    putchar('0');
    exit(0);
}
for(int i=2;i<=cnt;i++){
    if((a[i].x-a[i-1].x)&1){//为什么这么做？看子任务一，二的解释
        ans=a[i].x-1;
        break;
    }
    if((a[i].r-a[i].l)&1){
        ans=a[i].x;
        break;
    }
}
```

## 正解

我们仔细观察一下样例，会发现，只要当前竖线没有长度为奇数的线段，那么就可以继续向下铺，直到有新的线加入，或者距离下一条线只剩一列了，就停下。

我们继续思考，还有什么时候是不可以的呢？类比 $N=4$ 时的矩形思路，我们可以发现这样一个结论。

![](https://cdn.luogu.com.cn/upload/image_hosting/6ye7i04k.png)

~~我知道图有点抽象，但是凑合着看吧。~~

我们发现，最右边的竖线加进来的时候，它覆盖的区域原来就被覆盖了，并且那若干条竖线的 $x$ 坐标的奇偶性和这条竖线的奇偶性不同，所以不能加入，答案就是 $2$。 

还是类比矩形，我们发现还是有一个统计答案时候的细节问题，就是竖线间的距离，如果为奇数，那么答案就是距离减一。

那么我们使用两颗线段树，需要实现区间覆盖，查询区间内有无线段，查询全局有无长为奇数的线段，比较板子。

注意需要离散化。

## Code

```c++
/*by qwer6*/
#include<bits/stdc++.h>
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("______________________________")
namespace FastIO{
	inline int read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		a*=f;
		return a;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		std::stack<int>st;
		do{
		   st.push(x%10);
		   x/=10;
		}while(x);
		while(!st.empty())putchar(st.top()+'0'),st.pop();
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int N=2e5+5;
int n,m,cnt,tot,ans;
int x[N],y[N],xx[N],yy[N];
struct line{
	int l,r,x,tp;
	bool operator <(const line &a)const{return x<a.x;}
}a[N];
struct Node{
	int len,lmx,rmx,sum;
	bool flag;
	Node friend operator +(Node a,Node b){
		Node res;
		res.len=a.len+b.len,res.sum=a.sum+b.sum;
		res.lmx=a.lmx,res.rmx=b.rmx;
		if(a.lmx==a.len)res.lmx+=b.lmx;
		if(b.rmx==b.len)res.rmx+=a.rmx;
		res.flag=(a.flag|b.flag);
		if((a.rmx!=a.len)&&(b.lmx!=b.len)&&((a.rmx+b.lmx)&1))res.flag=1;
		return res;
	}
	Node operator +(const int &a)const{
		Node res=*this;
		res.flag=0;
		if(a)res.sum=res.lmx=res.rmx=res.len;
		else res.sum=res.lmx=res.rmx=0;
		return res;
	}
	bool odd(){return flag|(lmx&1)|(rmx&1);}
};
struct Segment_tree{
	Node c[N<<2];
	int tag[N<<2];
	#define ls p<<1
	#define rs p<<1|1
	#define mid (l+r>>1)
	void pushup(int p){c[p]=c[ls]+c[rs];}
	void Tag(int p,int v){
		tag[p]=v;
		c[p]=c[p]+v;
	}
	void pushdown(int p){
		if(tag[p]==-1)return ;
		Tag(ls,tag[p]);
		Tag(rs,tag[p]);
		tag[p]=-1;
	}
	void build(int p,int l,int r){
		tag[p]=-1;
		if(l==r){
			c[p].lmx=c[p].rmx=c[p].sum=c[p].flag=0;
			c[p].len=y[r+1]-y[l];
			return ;
		}
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
	void change(int p,int l,int r,int L,int R,int v){	 
		if(L<=l&&r<=R)return Tag(p,v);
		pushdown(p);
		if(mid>=L)change(ls,l,mid,L,R,v);
		if(mid<R)change(rs,mid+1,r,L,R,v);
		pushup(p);	
	}
	Node query(int p,int l,int r,int L,int R){
		if(L<=l&&r<=R)return c[p];
		pushdown(p);
		if(mid>=L&&mid<R)return query(ls,l,mid,L,R)+query(rs,mid+1,r,L,R);
		if(mid>=L)return query(ls,l,mid,L,R);
		return query(rs,mid+1,r,L,R);
	}
}Set[2];
int init(){
	int cnt=2,idx;
	for(int i=1,mi=0x3f3f3f3f;i<=n;i++){
		if((!x[i])&&mi>y[i]){
			mi=y[i];
			idx=i;
		}
	}
	for(int i=idx;i<=n;i++)xx[i-idx+1]=x[i],yy[i-idx+1]=y[i];
	for(int i=1;i<idx;i++)xx[n-idx+1+i]=x[i],yy[n-idx+1+i]=y[i];
	if(yy[1]==yy[2]){
		for(int i=2;i<=n;i++)x[i]=xx[i],y[i]=yy[i];
		for(int i=2;i<=n;i++)xx[i]=x[n+2-i],yy[i]=y[n+2-i];
	}
	x[1]=xx[1],y[1]=yy[1];
	x[2]=xx[2],y[2]=yy[2];
	for(int i=3;i<=n;i++){
		if(x[cnt]==xx[i]&&x[cnt-1]==xx[i])y[cnt]=yy[i];
		else if(y[cnt]==yy[i]&&y[cnt-1]==yy[i])x[cnt]=xx[i];
		else{
			cnt++;
			x[cnt]=xx[i];
			y[cnt]=yy[i];
		}
	}
	if(y[1]==y[2]){
		for(int i=2;i<=cnt;i++)xx[i]=x[i],yy[i]=y[i];
		for(int i=2;i<=cnt;i++)x[i]=xx[cnt+2-i],y[i]=yy[cnt+2-i];
	}
	return cnt;
}
signed main(){
	read(n),read(m);
	for(int i=1;i<=n;i++)read(x[i]),read(y[i]);	
	n=init();	
	for(int i=1;i<=n;i+=2){
		if(y[i]<y[i+1])a[(i+1)>>1]={y[i],y[i+1],x[i],1};
		else a[(i+1)>>1]={y[i+1],y[i],x[i],0};
	}
	cnt=n>>1;
	sort(a+1,a+cnt+1);
	sort(y+1,y+n+1);
	tot=unique(y+1,y+n+1)-y-1;
	for(int i=1;i<=cnt;i++){
		a[i].l=lower_bound(y+1,y+tot+1,a[i].l)-y;
		a[i].r=lower_bound(y+1,y+tot+1,a[i].r)-y;
	}
	Set[0].build(1,1,tot-1),Set[1].build(1,1,tot-1);
	for(int i=1,x,l,r;i<=cnt;i++){		
		l=a[i].l,r=a[i].r-1,x=a[i].x&1;
		if(Set[x^1].query(1,1,tot-1,l,r).sum)break;	
		Set[x].change(1,1,tot-1,l,r,a[i].tp);
		if(i==cnt){ans=m;break;}
		if(a[i].x!=a[i+1].x){
			if(Set[0].c[1].odd()||Set[1].c[1].odd())break;
			if(Set[0].c[1].sum&&Set[1].c[1].sum)continue;
			ans=a[i+1].x;
			if(Set[0].c[1].sum&&((ans&1)==1))ans--;
			if(Set[1].c[1].sum&&((ans&1)==0))ans--;
		}
	}
	write(ans);
}
```
