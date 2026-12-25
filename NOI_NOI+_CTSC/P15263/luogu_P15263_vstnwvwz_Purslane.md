想法肯定是，去贪。

经过基础的调整后，容易发现：最优状态下，一定有任何两条连线都相交（视作圆内部的连线）。

考虑枚举（固定）最短的线段，发现问题转化为求一张二分图的最大匹配。

发现每个左部点对应右部点的一个区间，且区间的左右端点都有单调性。那直接贪心就是对的，复杂度 $O(N^3)$。

图示：

![](https://cdn.luogu.com.cn/upload/image_hosting/apckfjxs.png)

深蓝色为固定的线段，浅蓝色圆弧为红色点可以匹配的区间。

参考代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2000+10;
 
int n,c,l[MAXN],ans[MAXN]; 

int calc_dis(int u,int v) {
	if(u>n) u-=n;
	if(v>n) v-=n;
	int dis=abs(l[u]-l[v]);
	return min(dis,c-dis);	
}

int calc(int x,int y) {
	int L=y+1,R=x+n-1,ans=1,lim=calc_dis(x,y);
	
	ffor(i,x+1,y-1) if(L<=R) {
		if(L<=R&&calc_dis(i,L)<lim) while(L<R&&calc_dis(i,L)<lim&&calc_dis(i,L+1)>calc_dis(i,L)) L++;
		if(L<=R&&calc_dis(i,L)>=lim) ans++,L++;
	}
	return ans;
}

int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>c;
	ffor(i,1,n) cin>>l[i],l[i+n]=l[i]+c;
	
	ffor(i,1,n) ffor(j,i+1,n) {
		int v=calc(i,j);
		ans[v]=max(ans[v],calc_dis(i,j));
	}
	roff(i,n/2,1) ans[i]=max(ans[i+1],ans[i]);
	ffor(i,1,n/2) cout<<ans[i]<<' ';
	return 0;
}
```
