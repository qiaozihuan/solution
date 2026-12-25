好题。

首先 $O(n^2)$ 的做法是显然的，我们枚举每一个点 $i$，从 $x_i$ 左边一直到 $1$ 枚举一遍，发现合法的一定是从 $x_i$ 到 $1$ 单调递增的，直接累加答案即可，注意要离散化，然后我们考虑优化。

首先枚举点对的问题有一个经典 trick 就是考虑分治，分治之后，对于一个区间 $[l,r]$ 答案由三部分组成，要么是**全在左边**，要么是**全在右边**，要么是**跨着 $mid$ 的答案**，所以我们只需要关心跨着 $mid$ 的情况，其余的递归求解就好。

考虑跨着左右的答案满足的条件，设左边的元素为 $A$，右边的元素为 $B$，显然有如下式子。

$$ A_x < B_x $$

$$ A_y < B_y $$

然后考虑中间不能包含任意一个点的限制，可以考虑，设 $up(A)$ 表示**大于** $A_y$ 的**最小值**，则有如下式子。

$$ up(A) > B_y $$

很好理解，显然有 $up(A) > A_x$，然后如果 $up(A) < B_x$ 的话，那么就不合法了。

类似地，设 $low(B)$ 表示**小于** $B_y$ 的**最大值**，则有如下式子。

$$ A_y < low(B) $$

这么多转移式子，我们想到用 CDQ 分治来做，但是怎么是**四维偏序**？

我们可以不考虑 $A_y < B_y$ 的限制，求出满足其他三组情况的限制，最后减去即可，减去的数量就是逆序对的数量。

时间复杂度 $O(n \log^2 n)$。

```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<cstdio>
#include<set>
#define int long long
using namespace std;
bool Test_MLE_start;
constexpr int N=400005;set<int> st;
int _=1,n,cnt=0,p[N],up[N],low[N],c[N];
struct node{int x,y;}a[N],x[N];
inline int reads(){
	int c=getchar(),x=0,f=1;
	while(!isdigit(c)){if(c=='-') f=-1;c=getchar();}
	while(isdigit(c)){x=(x<<3)+(x<<1)+(c^'0');c=getchar();}
	return x*f;
}inline void files(){
	freopen("point.in","r",stdin);
	freopen("point.out","w",stdout);
}inline void clr(){
//	Don't forget!

}
int lowbit(int x){return x&(-x);}
void add(int x,int d){for(int i=x;i<N;i+=lowbit(i)) c[i]+=d;}
int asks(int x){
	int cnt=0;
	for(int i=x;i>=1;i-=lowbit(i)) cnt+=c[i];
	return cnt;}
int cdq(int L,int R){
	if(L>=R) return 0;
	int mid=(L+R)>>1,res=cdq(L,mid)+cdq(mid+1,R);
	st.clear();st.insert(cnt+1);
	for(int i=mid;i>=L;i--){//A
		auto it=st.upper_bound(a[i].y);
		st.insert(a[i].y);
		x[i].x=a[i].y,x[i].y=*it;
	}st.clear();st.insert(1);
	for(int i=mid+1;i<=R;i++){//B
		auto it=st.lower_bound(a[i].y);it--;
		st.insert(a[i].y);
		x[i].x=*it,x[i].y=a[i].y;
	}sort(x+L,x+mid+1,[](auto a,auto b){return a.y<b.y;});
	sort(x+mid+1,x+R+1,[](auto a,auto b){return a.y<b.y;});
	int i=L,j=mid+1;//B>A
	for(;i<=mid;i++){
		while(j<=R&&x[i].y>=x[j].y){
			add(x[j].x,1);
			j++;
		}
		res+=asks(x[i].x);
	}for(int k=mid+1;k<j;k++) add(x[k].x,-1);
	return res;}
int calc(int x){return x*(x-1)/2;}
int nxd(){
	int res=0;memset(c,0,sizeof(c));
	for(int i=1;i<=n;i++) res+=asks(a[i].y-1),add(a[i].y,1);
	return calc(n)-res;} 
bool Test_MLE_end;
signed main(){
//	printf("%lf Mb\n",(&Test_MLE_end-&Test_MLE_start-1)/1024.0/1024.0);
	files();
//	_=reads();
	while(_--){
		clr();n=reads();
		for(int i=1;i<=n;i++) p[++cnt]=a[i].x=reads(),p[++cnt]=a[i].y=reads();
		sort(p+1,p+cnt+1),cnt=unique(p+1,p+cnt+1)-p-1;
		for(int i=1;i<=n;i++){
			a[i].x=lower_bound(p+1,p+cnt+1,a[i].x)-p+1;
			a[i].y=lower_bound(p+1,p+cnt+1,a[i].y)-p+1;
		}sort(a+1,a+n+1,[](auto a,auto b){return a.x<b.x;});cnt+=5;
		printf("%lld\n",cdq(1,n)-nxd());
	}return 0;
}
```
