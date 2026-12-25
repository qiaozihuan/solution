对于在矩形内统计的问题，我们通常可以枚举左右端位置来解决，但是这道题目要求是正方形内，这代表着我们的 $y$ 轴方向的长度是会受到 $x$ 轴上的长度的影响的，但是如果我们再考虑 $x$ 轴的范围，那么实在是太复杂了。

所以这道题目有一个好方法，就是枚举两个点，只处理 $x$ 距离和 $y$ 的距离中比较短的距离进行处理。

那么我们就可以只处理 $x$ 差值更小的，然后再交换 $x$ 和 $y$ 的值，然后注意去重。

我们剩下的就是直接枚举左右，然后按照 $y$ 值排序，由于是反复加入的过程，可以直接插入排序，这样单次操作为 $O(n)$ 的，效率较高，接下来枚举下端点，然后用双指针得到可选取值的范围即可。

去重就是在最高的作为最高点的点和下端距离与 $x$ 相等时的情况，需要减去。

最后由于我们是枚举左右端点来解决的，所以需要加一表示空集的情况。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,ans,tmp,b[205],cnt;
struct P{
	int x,y;
}a[205];
bool cmp(P a,P b){
	return a.x<b.x;
}
void solve(){
	for(int i=1;i<=n;i++){
		cnt=0;
		b[0]=-2e9;
		for(int j=i;j<=n;j++){
			b[++cnt]=a[j].y;
			for(int i=cnt;i>=2;i--){
				if(b[i]<b[i-1])swap(b[i],b[i-1]);
				else break;
			}
			if(a[j].x-a[i].x<abs(a[j].y-a[i].y))continue;
			int up=max(a[i].y,a[j].y),down=min(a[i].y,a[j].y),len=a[j].x-a[i].x;
			int w1=upper_bound(b+1,b+cnt+1,up)-b-1,w2=0;
			for(int k=1;k<=cnt;k++){
				if(b[k]>down||b[k]+len<up)continue;
				while(w1<cnt&&b[k-1]+len+1>=b[w1+1])w1++;
				while(w2<cnt&&b[k]+len>=b[w2+1])w2++;
				ans+=w2-w1+1;
				if(b[w2]-b[k]==len)tmp++;
			}
		}
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i].x>>a[i].y;
	sort(a+1,a+n+1,cmp);
	solve();
	for(int i=1;i<=n;i++)swap(a[i].x,a[i].y);
	sort(a+1,a+n+1,cmp);
	solve();
	cout<<ans-tmp/2+1;
	return 0;
}
``````
