首先考虑 $k$ 的最大值，对排列 $p$ 建立大根笛卡尔树。

不难发现若一个点如果在最左或最右链上，那么它的贡献为 $0$，否则贡献为它父亲节点的权值。

所以 $n$ 的子节点贡献一定为 $0$，$n-1$ 最多一个子节点产生贡献，其余值的两个子节点都可以产生贡献（除了 $1$ 和 $2$）。

考虑构造一个美感度最大的方案：$p_n=n,p_1=n-1,p_3=n-2,p_5=n-3,\dots$，$p_2,p_4,\dots$ 中填入较小的数。

美感度表示为 $(n-1)+(n-2)+(n-2)+(n-3)+\dots$，而且可以通过调整子节点数决定每个值是否出现。

那么 $k$ 可以表示为 $(n-1)+(n-2)+\dots+k^{\prime}$。其中 $k^{\prime}$ 为 $k$ 从大到小依次减去每个值之后的剩余的非负数。

因为 $1$ 不可能有子节点，$k^{\prime}=1$ 时没有对应的笛卡尔树。这时只需要将倒数第二个数减一，$k^{\prime}$ 加一。

但是这可能会出现结尾两个 $2$ 的现象，依然不合法，不过这只会在 $n\le 5$ 时发生，特判即可。

知道 $k$ 的组成之后输出对应笛卡尔树的排列即可，时间复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define pb push_back
#define v(x) vector<x>
static char obuf[1000000],*p3=obuf;
inline void pc(char x){
	(p3-obuf<1000000)?(*p3++=x):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=x);
}
inline void write(int x){
	char c[45];
	int len=0;
	if(x<0)x=-x,pc('-');
	while(x)c[len++]=x%10+'0',x/=10;
	while(len--)pc(c[len]);
}
void l_write(){
	fwrite(obuf,p3-obuf,1,stdout);
}
int T,ID,n;
long long k;
signed main(){
	cin>>T>>ID;
	while(T--){
		cin>>n>>k;
		if(k==1||(n==4&&k==4)||(n==5&&k==8)){
			write(-1);
			pc('\n');
			continue;
		}
		v(int)vc,dl,cnt(n+1,0);
		int nw=n-1,ck=1;
		for(int i=1;i<=n-2;i++){
			if(k>=nw){
				dl.pb(nw);
				k-=nw;
			}else ck=0;
			if(i%2==1) nw--;
		}
		if(k>0){
			if(ck){
				write(-1);
				pc('\n');
				continue;
			}
			if(k>=2) dl.pb(k);
			else{
				int lst=dl.back();
				dl.pop_back();
				dl.pb(lst-1),dl.pb(2);
			}
		}
		if(!dl.empty()){
			for(int i:dl) cnt[i]++;
			int id=dl[0];
			while(cnt[id]!=0) id--;
			for(int i=n-1;i>=1;i--)if(cnt[i]>0){
				if(cnt[i]==2){
					vc.pb(id);
					cnt[id]=-1;
					while(cnt[id]!=0) id--;
				}
				vc.pb(i);
			}
		}
		vc.pb(1),vc.pb(n);
		for(int i=n-1;i>=2;i--){
			if(cnt[i]==0) vc.pb(i);
		}
		for(int i=0;i<n;i++) {
			write(vc[i]);
			pc(' ');
		}
		pc('\n');
	}
	l_write();
	return 0;
}
```
