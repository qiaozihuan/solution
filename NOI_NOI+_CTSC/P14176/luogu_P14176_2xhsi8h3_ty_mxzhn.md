记录每行每列目前最后修改的颜色和时间。

若一个位置 $(x,y)$ 为红色，则 $x$ 行和 $y$ 列都是红色，或其中红色一边修改的时间更晚。

若一个两个区间 $([x,x+k-1],[y,y+k-1])$ 对应的正方形为红色，则两个区间都是全红，或一边全红，另一边最晚的白色也在这边最早的红色之前修改。

若我们可以记录一个区间内最晚修改的白色和最早修改的红色，则第二种成功的方法可以简单表示。

用树状数组维护即可。

一次一行或一列的修改可以影响至多 $k$ 个区间。每次暴力计算最大最小值，复杂度 $O(nk(k+\log n))$。


赛时代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

int n,k;
int A,B;
pair<int,int> a[500007],b[500007];
typedef long long ll;
struct BIT{
	ll tr[500007];
	void upd(int p,int x){
		p++;
		for(;p<=n+1;p+=p&-p) tr[p]+=x;
	}
	ll qry(int p){
		p++;
		if(p==0) return 0;
		ll r=0;
		for(;p>=1;p-=p&-p) r+=tr[p];
		return r;
	}
}T[4];
ll ANS=0;
void chk(int Y,int x,int c){
	if(Y==1){
		int mxwhite=-1,mnred=0x3f3f3f3f;
		for(int j=x;j<=x+k-1;j++){
			if(a[j].second==0) mxwhite=max(mxwhite,a[j].first);
			else mnred=min(mnred,a[j].first);
		}
		if(mxwhite<0){
			A+=c;
			T[1].upd(mnred,c);
			ANS+=c*T[2].qry(mnred);
		}else{
			T[3].upd(mxwhite,c);
			ANS+=c*(T[0].qry(n)-T[0].qry(mxwhite-1));
		}
	}else{
		int mxwhite=-1,mnred=0x3f3f3f3f;
		for(int j=x;j<=x+k-1;j++){
			if(b[j].second==0) mxwhite=max(mxwhite,b[j].first);
			else mnred=min(mnred,b[j].first);
		}
		if(mxwhite<0){
			B+=c;
			T[0].upd(mnred,c);
			ANS+=c*T[3].qry(mnred);
		}else{
			T[2].upd(mxwhite,c);
			ANS+=c*(T[1].qry(n)-T[1].qry(mxwhite-1));
		}
	}
}
signed main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++) a[i]=b[i]=make_pair(0,1);
	for(int j=1;j<=n-k+1;j++) chk(0,j,1),chk(1,j,1);
	for(int i=1,w,y,x;i<=n;i++){
        cin>>w>>y>>x;
		for(int j=max(x-k,1);j<=min(x,n-k+1);j++) chk(y,j,-1);
		(y==1?a:b)[x]=make_pair(i,w);
		for(int j=max(x-k,1);j<=min(x,n-k+1);j++) chk(y,j, 1);
		cout<<ANS+1ll*A*B<<endl;
	}
	return 0;
}
```
