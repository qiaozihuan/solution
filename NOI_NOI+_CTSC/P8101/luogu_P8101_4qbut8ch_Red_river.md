### 题目大意

这道题其实就是一道凸包的模板题，大概题意就是给你一个 $N$ 然后在这 $N$ 组数据中每组挑一个点来相加，得到最大的两数平方和。其实这几个向量就是几个点而已，然后求最大的凸包，及所有的凸包之和就行了。

### 题意分析

竟然是凸包，那我们就有法了啊。每次输入就先排好序，再接着用凸包来求，毕竟如果没有序的话就不符合贪心了。毕竟该算法本身就是顺时针或逆时针转，遇到右拐或左拐就跳出，因为这样的话就是凹包了，与题意不相符。再接着，我们找到纵坐标最小的点来枚举起点，因为这个点一定在凸包上。再接着看上凸包和下凸包壳，如果叉积小于等于零的话，就说明不合法，就跳出来。**即化简为一个栈，不合法跳出，合法则继续**。可以用闵可夫斯基和优化，但此处并没使用，毕竟时间复杂度已经够用了。具体可以参考注释理解。

### CODE

```cpp
#include<bits/stdc++.h>
#define wk(x) write(x),putchar(' ')
#define wh(x) write(x),putchar('\n')
#define int long long
#define INF 2147483647
#define mod 998244353
#define N 200005
#define NO printf("No\n")
#define YES printf("Yes\n")
#define f(x,k,y) for(int x=k;x<=y;x++)
using namespace std;
int n,m,ans,num,cnt,tot;
int head[N],dis[N];

struct X{
	int x,y,id;
	X(){};
}f[N],wis[N],k,sum;

struct sat2{
	int x,y;
	double p;
	sat2(){}
}vis[N*2];

X got(X a,X b){
	if(a.y==b.y){
		if(a.x>b.x) return a;
		else return b;
	}
	if(a.y<b.y){
		return a;
	}
	return b;
}

struct node{//叉积，正负性等
	X add(X a,X b){X c;c.x=a.x+b.x,c.y=a.y+b.y;return c;}
	X sub(X a,X b){X c;c.x=a.x-b.x,c.y=a.y-b.y;return c;}
	bool pd(X a,X b){return sgn(a.x-b.x)==0&&sgn(a.y-b.y)==0;}
	int Cross(X a,X b){return a.x*b.y-a.y*b.x;}
	int sgn(int x){if(abs(x)==0) return 0;else return x<0?-1:1;}
}_;

void qsort2(int l,int r){
	int i=l,j=r;
	long double mid=vis[(l+r)/2+1].p;
	while(i<=j){
		while(vis[i].p<mid) i++;
		while(vis[j].p>mid) j--;
		if(i<=j){
			swap(vis[i],vis[j]);
			i++,j--;
		}
	}
	if(l<j) qsort2(l,j);
	if(i<r) qsort2(i,r);
}

void qsort(int l,int r){
	int i=l,j=r;
	int mid=f[(l+r)/2+1].x,midy=f[(l+r)/2+1].y;
	while(i<=j){
		while(_.sgn(f[i].x-mid)<0||(_.sgn(f[i].x-mid)==0&&_.sgn(f[i].y-midy)<0)) i++;
		while(_.sgn(f[j].x-mid)>0||(_.sgn(f[j].x-mid)==0&&_.sgn(f[j].y-midy)>0)) j--;
		if(i<=j){
			swap(f[i],f[j]);
			i++,j--;
		}
	}
	if(l<j) qsort(l,j);
	if(i<r) qsort(i,r);
}

int get(int n){//取上凸壳和下凸壳
	qsort(0,n-1);int v=0;
	for(int i=0;i<n;i++){
		while(v>1&&_.Cross(_.sub(wis[v-1],wis[v-2]),_.sub(f[i],wis[v-1]))<=0) v--;
		wis[v++]=f[i];
	}
	int j=v;
	for(int i=n-2;i>=0;i--){
		while(v>j&&_.Cross(_.sub(wis[v-1],wis[v-2]),_.sub(f[i],wis[v-1]))<=0) v--;
		wis[v++]=f[i];
	}
	if(n>1) v--;
	return v;
}

void read(int &x)
{
	x=0;int ff=1;char ty;
	ty=getchar();
	while(!(ty>='0'&&ty<='9'))
	{
		if(ty=='-') ff=-1;
		ty=getchar();
	}
	while(ty>='0'&&ty<='9')
		x=(x<<3)+(x<<1)+ty-'0',ty=getchar();
	x*=ff;return;
}

void write(int x)
{
	if(x==0){
		putchar('0');return;
	}
	if(x<0){
		x=-x;putchar('-');
	}
	char asd[201];int ip=0;
	while(x) asd[++ip]=x%10+'0',x/=10;
	for(int i=ip;i>=1;i--) putchar(asd[i]);
	return;
}

signed main()
{
//	freopen("multiple.in","r",stdin);
//	freopen("multiple.out","w",stdout);
	read(n);for(int i=1;i<=n;i++){
		read(dis[i]);
		for(int j=0;j<dis[i];j++) read(f[j].x),read(f[j].y);
		int len=get(dis[i]);k.x=k.y=k.id=INF;
		for(int j=0;j<len;j++) wis[j].id=j+1,k=got(k,wis[j]);
		sum.x+=k.x,sum.y+=k.y;
		for(int j=k.id-1;j>0;j--){
			vis[cnt].x=wis[j-1].x-wis[j].x;
			vis[cnt].y=wis[j-1].y-wis[j].y;
			vis[cnt].p=atan2(vis[cnt].y,vis[cnt].x);
			cnt++;
		}
		if(len){
			vis[cnt].x=wis[len-1].x-wis[0].x;
			vis[cnt].y=wis[len-1].y-wis[0].y;
			vis[cnt].p=atan2(vis[cnt].y,vis[cnt].x);
			cnt++;
		}
		for(int j=len-1;j>=k.id;j--){
			vis[cnt].x=wis[j-1].x-wis[j].x;
			vis[cnt].y=wis[j-1].y-wis[j].y;
			vis[cnt].p=atan2(vis[cnt].y,vis[cnt].x);//atan2：极角函数
			cnt++;
		}
	}
	qsort2(0,cnt-1);//排序（极角来排）
	int ans=sum.x*sum.x+sum.y*sum.y;
	for(int i=cnt-1;i>=0;i--){//统计答案
		sum.x+=vis[i].x,sum.y+=vis[i].y;
		ans=max(ans,(sum.x*sum.x+sum.y*sum.y));
	}
	wh(ans);
	return 0;
}
```
