~~感觉和 ez ver. 差不多，思路也一样，这题真有蓝吗？~~

显然，第一次翻转区间 $[1,n]$。这时，会出现三种情况：

1. $n$ 盏灯全部亮了。由于损坏的灯泡不会连续两次取反，所以直接对区间 $[1,n]$ 再进行翻转，此时剩下两个坏的灯泡**一定**是亮着的。可以用递归找到这两个位置，每次将区间一分为二后继续找亮着的位置。不用把两边都查一次，可以记录区间坏的灯泡的数量，只用查一边就行了。

2. $n$ 盏灯亮了 $n-2$ 盏。此时和第一种情况差不多，只不过是找 $0$ 的位置。

3. $n$ 盏灯亮了 $n-1$ 盏。个人认为相对来说这是最麻烦的，~~有实力的大佬勿喷。~~ 那么先找到一个 $0$ 的位置，然后全部反转，看哪边有 $1$ 就在哪边找。可是想要拿满分需要 $21$ 次以内（包括）完成，这样操作翻转后查询一次太不划算了，需要 $22$ 次才能完成。所以翻转后直接二分。但问题又出现了，如何在不多询问一次的情况下知道刚才查出的第一盏坏的灯翻转后的状态？实际上，我们不需要知道。在二分时，如果区间包含第一盏坏的灯，需要挑不含第一盏坏的灯的一半询问。这样仍然能够找到另一盏坏的灯，而且能在 $21$ 次以内完成。

```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define ptc putchar
#define pii pair<int,int>
#define fi first
#define se second
#define yes puts("Yes");
#define no puts("No");
using namespace std;
int t;
int n;
int x;
vector<int> ans;
void ask1(int x,int y){
	printf("1 %d %d\n",x,y);
	fflush(stdout);
}
int ask2(int x,int y){
	printf("2 %d %d\n",x,y);
	fflush(stdout);
	return x;
}
void print3(int x,int y){
	printf("3 %d %d\n",x,y);
	fflush(stdout);
	return;
}
void dfs1(int l,int r,int lst){
	if(l+1==r&&lst==2){
		ans.push_back(l);
		ans.push_back(r);
		return;
	}
	if(l==r){
		ans.push_back(l);
		return;
	}
	int mid=l+r>>1;
	ask2(l,mid);
	scanf("%d",&x);
	int cntl,cntr;
	cntl=mid-l+1-x;
	cntr=lst-cntl;
	if(cntl) dfs1(l,mid,cntl);
	if(cntr) dfs1(mid+1,r,cntr);
	return;
}
void dfs2(int l,int r,int lst){
	if(l+1==r&&lst==2){
		ans.push_back(l);
		ans.push_back(r);
		return;
	}
	if(l==r){
		ans.push_back(l);
		return;
	}
	int mid=l+r>>1;
	ask2(l,mid);
	scanf("%d",&x);
	int cntl,cntr;
	cntl=x;
	cntr=lst-cntl;
	if(cntl) dfs2(l,mid,cntl);
	if(cntr) dfs2(mid+1,r,cntr);
	return;
}
int main(){
	scanf("%d",&t);
	while(t--){
		ans.clear();
		scanf("%d",&n);
		ask1(1,n);
		ask2(1,n);
		scanf("%d",&x);
		if(x==n-2){//亮了n-2盏，直接找0。
			dfs1(1,n,2);
			print3(min(ans[0],ans[1]),max(ans[0],ans[1]));
		}
		else if(x==n-1){//亮了n-1盏，先找0，翻转后找1。
			int l=1,r=n,mid;
			while(l<r){
				mid=l+r>>1;
				ask2(l,mid);
				scanf("%d",&x);
				if(x!=mid-l+1) r=mid;
				else l=mid+1;
			}
			ans.push_back(l);
			int ans1=l;
			ask1(1,n);
			l=1;
			r=n;
			while(l<r){
				mid=l+r>>1;
				if(l<=ans1&&ans1<=mid){
					ask2(mid+1,r);
					scanf("%d",&x);
					if(x) l=mid+1;
					else r=mid;
				}
				else{
					ask2(l,mid);
					scanf("%d",&x);
					if(x) r=mid;
					else l=mid+1;
				}
			}
			ans.push_back(l);
			print3(min(ans[0],ans[1]),max(ans[0],ans[1]));
		}
		else{//全亮了，翻转后找1。
			ask1(1,n);
			dfs2(1,n,2);
			print3(min(ans[0],ans[1]),max(ans[0],ans[1]));
		}
	}
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/243565623)。
