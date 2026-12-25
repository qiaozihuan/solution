## 思路
因为公路上的家庭只会向远离公路的方向前进，所以定义状态 $f_{i,0/1/2/3}$ 表示在第 $i$ 户家庭设置集合点，且第 $1$ 至 $i$ 户家庭一共设立了 $0/1/2/3$ 个集合点所需的最小费用。

先考虑暴力转移。令 $d_i$ 表示第 $i$ 户家庭到第一户家庭的距离，$t_i$ 表示该户家庭的人数，则有状态转移方程如下：

$$
f_{i,k}=\min_{0\leq{j}<{i}}{\lbrace{f_{j,k-1}+\sum^{i-1}_{l=j+1}{(d_i-d_l)\times{t_l}}}\rbrace}
$$

运用乘法分配律，把求和展开得到：

$$
\sum^{i-1}_{l=j+1}{d_i\times{t_l}-d_l\times{t_l}}
$$

把 $d_i$ 提出来：

$$
d_i\times{\sum^{i-1}_{l=j+1}{t_l}}-{\sum^{i-1}_{l=j+1}{d_l\times{t_l}}}
$$

可以用前缀和来表示这个式子。

令 $st_i=\sum^{i}_{j=1}{t_j}$，$sd_i=\sum^{i}_{j=1}{d_j\times{t_j}}$，则原方程式可表示为：

$$
f_{i,k}=\min_{0\leq{j}<{i}}{\lbrace{f_{j,k-1}+(st_{i-1}-st_j)\times{d_i}-(sd_{i-1}-sd_j)}\rbrace}
$$

展开再提炼，就有：

$$
f_{i,k}=\min_{0\leq{j}<{i}}{\lbrace{f_{j,k-1}-st_j\times{d_i}+sd_j}\rbrace}+st_{i-1}\times{d_i}-sd_{i-1}
$$

可以使用滚动数组把 $k$ 这一维省掉：

$$
f_{i}=\min_{0\leq{j}<{i}}{\lbrace{f_{j}-st_j\times{d_i}+sd_j}\rbrace}+st_{i-1}\times{d_i}-sd_{i-1}
$$

这就已经是一个很标准的斜率优化式子了，令：

$$
y=f_i+st_{i-1}\times{d_i}-sd_{i-1}
$$

$$
k=-st_j
$$

$$
x=d_i
$$

$$
b=f_j+sd_j
$$

再令最终的答案为 $ans$，终点到第一户家庭的距离为 $L$，则：

$$
ans=\min_{1\leq{i}\leq{n}}{\lbrace{f_i+(st_n-st_i)\times{L}-(sd_n-sd_i)}\rbrace}
$$

用李超线段树维护即可，时间复杂度 $O(n\log{n})$。

## 代码
~~~cpp
#include<iostream>
#include<cstring>
#define int long long
using namespace std;
const int N=2e5+10;
int dis[N],st[N],f[N],sd[N],dp[N];
//f[i][k]=min(f[i][k],f[j][k-1]+(st[i-1]-st[j])*dis[i]-(sd[i-1]-sd[j]));
//f[i]=f[j]+st[i-1]*dis[i]-st[j]*dis[i]-sd[i-1]+sd[j]
//f[i]-st[i-1]*dis[i]+sd[i-1]=-st[j]*dis[i]+f[j]+sd[j];
inline int read(){
	int sig=0,x=0,ch=getchar();
	while(!isdigit(ch))sig|=ch=='-',ch=getchar();
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	return sig?-x:x;
}
void write(int x){
	if(x<0)x=-x,putchar('-');
	if(x>9)write(x/10);
	putchar(x%10+48);
}
inline int X(int i){return dis[i];}
inline int K(int j){return -st[j];}
inline int B(int j){return f[j]+sd[j];}
struct SEG{
	int k,b;
	int ls,rs;
	SEG(){ls=rs=0;k=1e16,b=0;}
	SEG(int K,int B){
		k=K,b=B;
	}
}t[N<<1];int tot;
inline int New(){
	t[++tot].k=0;
	t[tot].b=1e16;
	t[tot].ls=t[tot].rs=0;
	return tot;
}
inline int calc(SEG a,int x){
	return a.k*x+a.b;
}
inline bool cover(SEG b,SEG a,int x){
	return calc(a,x)>=calc(b,x);
}
void Insert(int p,int l,int r,SEG num){
	num.ls=t[p].ls,num.rs=t[p].rs;
	if(cover(num,t[p],l)&&cover(num,t[p],r)){t[p]=num;return ;}
	int mid=(l+r)>>1;
	if(cover(num,t[p],mid))swap(num,t[p]);
	if(cover(num,t[p],l)){
		if(!t[p].ls)t[p].ls=New();
		Insert(t[p].ls,l,mid,num);	
	}
	if(cover(num,t[p],r)){
		if(!t[p].rs)t[p].rs=New();
		Insert(t[p].rs,mid+1,r,num);
	}
}
inline int query(int p,int l,int r,int x){
	int ans=1e16;
	int mid=(l+r)>>1;
	if(x<mid&&t[p].ls)ans=query(t[p].ls,l,mid,x);
	if(x>mid&&t[p].rs)ans=query(t[p].rs,mid+1,r,x);
	ans=min(ans,calc(t[p],x));
	return ans;
}
signed main(){
	memset(dp,0x3f,sizeof(dp));
	int n,l;n=read(),l=read();
    int start=0,ans=1e16;
	for(int i=1;i<=n;i++){
		dis[i]=read(),st[i]=read();
        if(i==1)start=dis[i];
        dis[i]-=start;
		sd[i]=sd[i-1]+dis[i]*st[i];
		st[i]+=st[i-1];
	}
    dis[n+1]=l-start;
	New();
	Insert(1,0,l,SEG(K(0),B(0)));
	for(int k=1;k<=3;k++){
		for(int i=1;i<=n;i++)f[i]=dp[i];
		for(int i=1;i<=n;i++){
			dp[i]=query(1,0,l,X(i))+st[i-1]*dis[i]-sd[i-1];
			Insert(1,0,l,SEG(K(i),B(i)));
		}
	}
	for(int i=1;i<=n;i++){
		ans=min(ans,dp[i]+(st[n]-st[i])*dis[n+1]-(sd[n]-sd[i]));
	}
	write(ans);
} 
~~~
