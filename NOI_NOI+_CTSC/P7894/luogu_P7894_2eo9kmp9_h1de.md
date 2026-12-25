双端队列的一篇题解。\
先寻找一些性质。$\\$
会发现一枚固定的棋子相当于将前面的答案翻转再都加上一，然后加到后面知道下一枚固定的棋子之前，再发现夹在两个固定的棋子中的答案可以一起计算。$\\$
考虑一次处理第 $i$ 枚固定棋子和第 $i+1$ 枚固定棋子之间的答案。每次翻转之后都可能产生一段新的区间，由于区间先后顺序可能需要翻转，所以考虑用双端队列维护。整体加一是简单的，直接一开始先减去相对的值，后面直接加上 $i$。考虑怎么维护翻转，进一步发现翻转有三种情况，一种是 $x_i-x_{i-1}=x_{i+1}-x_i$，这种直接将区间队列反转就行。 一种是 $x_i-x_{i-1}< x_{i+1}-x_i$，这种时候翻转后多余的部分一次都跳不了，直接在队列后面加上一段 $val$ 为 $-i$ 的区间就可以了。另外一种是 $x_i-x_{i-1}>x_{i+1}-x_i$，这种时候就要在队列末端减去若干个区间或者缩短末端区间的长度。$\\$
维护好每一次翻转后的队列，就可以直接二分放置棋子的位置属于哪个区间，对应计算答案即可，复杂度 $O(n+q\log n)$。$\\$
这种方法感觉思维量很小，主要是实现时要想清楚每做的是什么。$\\$
代码实现时用 $a_i$ 表示 $x_i$，结构体 $x$ 存储询问。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
ll read() {
	ll x=0,f=1;
	char ch=getchar();
	while (ch<'0'||ch>'9') {
		if (ch=='-') f=-1;
		ch=getchar();
	}
	while (ch>='0'&&ch<='9') {
		x=x*10+ch-48;
		ch=getchar();
	}
	return x*f;
}
const ll N=3e6+10;
ll n,q,a[N],head;
struct Query{
	ll x,pos;
	friend bool operator<(Query x,Query y){
		return x.x<y.x;
	}
}x[N];
ll ans[N];
struct Section{
	ll l,r,v;
};
deque<Section> qq;
signed main(){
//	freopen("ju.in","r",stdin);
//	freopen("ju.out","w",stdout);
	n=read();
	q=read();
	for (int i=1;i<=n;i++) a[i]=read();
	a[n+1]=1e18;
	for (int i=1;i<=q;i++){
		x[i].x=read();
		x[i].pos=i;
	}
	sort(x+1,x+1+q);
	head=1;
	while(x[head].x<a[1]) head++;
	qq.push_front({1ll,(ll)(1e18),0ll});
	for (int i=1;i<=n;i++){
//		cout<<i<<":\n";
		if(i&1){
			while(qq.size()>1&&qq.back().r-qq.front().l+1>a[i+1]-a[i]-1){
				Section now=qq.front();
				qq.pop_front();
				if(qq.back().r-qq.front().l+1<a[i+1]-a[i]-1) {
					qq.push_front(now);
					qq.front().l=qq.back().r-(a[i+1]-a[i]-1)+1;
				}
			}
			if(qq.back().r-qq.front().l+1>a[i+1]-a[i]-1) {
				ll tmp=qq.front().v;
				qq.pop_front();
				qq.push_front({1,a[i+1]-a[i]-1,tmp});
			}
			if(qq.back().r-qq.front().l+1<a[i+1]-a[i]-1) qq.push_front({qq.back().r-(a[i+1]-a[i]-1)+1,qq.front().l-1,-i});
//			for (Section now:qq){
//				cout<<now.l<<" "<<now.r<<" "<<now.v<<"\n";
//			}
			while(head<=q&&x[head].x<a[i+1]){
				ll l=0,r=qq.size()-1,pos;
				while(l<=r){
					ll mid=(l+r)/2;
					if(x[head].x-a[i]<=a[i+1]-a[i]-1-(qq[mid].l-qq.front().l)){
						pos=mid;
						l=mid+1;
					} else r=mid-1;
				}
				ans[x[head].pos]=qq[pos].v+i;
				head++;
			}
		} else {
			while(qq.size()>1&&qq.back().r-qq.front().l+1>a[i+1]-a[i]-1){
				Section now=qq.back();
				qq.pop_back();
				if(qq.back().r-qq.front().l+1<a[i+1]-a[i]-1) {
					qq.push_back(now);
					qq.back().r=qq.front().l+(a[i+1]-a[i]-1)-1;
				}
			}
			if(qq.back().r-qq.front().l+1>a[i+1]-a[i]-1) {
				ll tmp=qq.front().v;
				qq.pop_front();
				qq.push_front({1,a[i+1]-a[i]-1,tmp});
			}
			if(qq.back().r-qq.front().l+1<a[i+1]-a[i]-1) qq.push_back({qq.back().r+1,qq.front().l+(a[i+1]-a[i]-1)-1,-i});
//			for (Section now:qq){
//				cout<<now.l<<" "<<now.r<<" "<<now.v<<"\n";
//			}
			while(head<=q&&x[head].x<a[i+1]){
				ll l=0,r=qq.size()-1,pos;
				while(l<=r){
					ll mid=(l+r)/2;
					if(x[head].x-a[i]>qq[mid].l-qq.front().l){
						pos=mid;
						l=mid+1;
					} else r=mid-1;
				}
				ans[x[head].pos]=qq[pos].v+i;
				head++;
			}
		}
	}
	for (int i=1;i<=q;i++){
		printf("%lld\n",ans[i]);
	}
}
```
