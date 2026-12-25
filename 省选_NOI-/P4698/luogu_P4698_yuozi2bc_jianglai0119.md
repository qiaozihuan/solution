初看题面，毫无思绪。

观看数据范围：$\forall 1\le i,j\le n$，若 $p_i<p_j$，则 $c_i \le c_j$。

说明什么？

~~这个问题很现实。~~ **房间容量越大，维护费用越高。**

我们可以把每个房间以容量为第一关键字，排一趟序（房间容量高的放在前面）。容量相同比较维护价格，大的整前面。这样排序可以保证房价按照维护价格从大到小下来。  
**注意不能直接以维护费用排序！**  
（问题：万一费用相同但人数不同呢？）

每个订单找到第 $i$ 个房间，如果他可行，他前面的房间都可以。  
**换句话来说就是每个订单的最优解就是满足条件的房间中的最后一个。**     
可以用二分实现。  
但是不一定这个最优解的房间一定没被选过，可以用链表或并查集跳转。

每个订单也要以人数从大到小（相同时按金额从小到大）排一趟。
这样的话求出来是最优解。

讲完了！

AC code

```cpp
#include<bits/stdc++.h>
#define int long long //十年 OI 一场空，不开 long long 见祖宗
using namespace std;
const int maxn=500005;
int n,m,k,cnt,ans;
int pre[maxn],bns[maxn];
struct Room{
	int c,p;
	bool operator <(const Room &B)const{return p>B.p||p==B.p&&c>B.c;}
}room[maxn];
struct Custom{
	int v,d;
	bool operator <(const Custom &B)const{return v>B.v||v==B.v&&d<B.d;}
}custom[maxn];
int read(){
	int ret=0,f=1;
	char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-f;c=getchar();}
	while(isdigit(c))ret=ret*10+(c&15),c=getchar();
	return ret*f;
}
int get_pre(int x){return pre[x]==x?x:pre[x]=get_pre(pre[x]);}
int find(int x){
	int L=1,R=n,ans;
	while(L<=R){
		int mid=L+(R-L>>1);
		if(room[mid].p>=x)ans=mid,L=mid+1;else R=mid-1;
	}
	return R;
}
signed main(){
	n=read(),m=read(),k=read();
	for(int i=1;i<=n;i++)room[i].c=read(),room[i].p=read(),pre[i]=i;
	for(int i=1;i<=m;i++)custom[i].v=read(),custom[i].d=read();
	sort(room+1,room+n+1),sort(custom+1,custom+m+1);
	for(int i=1;i<=m;i++){
		int x=get_pre(find(custom[i].d));
		if(x){
			if(custom[i].v-room[x].c<=0)continue;
			bns[++cnt]=custom[i].v-room[x].c;pre[x]=get_pre(x-1);
		}
	}
	sort(bns+1,bns+cnt+1);reverse(bns+1,bns+cnt+1);
	for(int i=1;i<=min(k,cnt);i++)ans+=bns[i];
	printf("%lld",ans);
	return 0;
}

```
**警告：抄题解会得到最宝贵的用户名颜色：${\color{brown} 棕}$**
