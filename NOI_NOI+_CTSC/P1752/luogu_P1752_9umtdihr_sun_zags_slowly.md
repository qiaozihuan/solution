卡了很久，因为先开始的算法假掉了。

题意比较明确了，但是要注意那个 $p+q$ 啊和 $n$ 不一定相等。

## 思路：

首先不难想到，轮数就是取的个数最大的人取的个数，要使其最小，那就是最大值最小，好的没问题上二分。

限制完每个人最多选的次数以后，考虑贪心。

一开始的思路是先按挑剔的人选，然后反悔贪心，不过选完后剩的不一定满足一定能替换挑剔的人，然后就假了。

欸然后怎么办，欸那既然确定了最大选的个数，谁选都一样，我们就先把挑剔的人个数拉到最满，然后再说。

为了给穷人留活路，在所有能选的里面选价格高的。把挑剔的人选完以后让穷人从剩的里面选。

哦，选也是有策略的，先让限制最满的选掉，这样可以让人最多。

好我们选完了，这样是最优吗？可能有钱太高了，穷人可以拿挑剔的人置换出来吗？

想想，不可能，如果有，置换出来了，那么可以保证这个美味度不满足条件，要是满足那前面选的就不是价格高的了。

欸好像做完了？哦别忘了判断一下事儿不多的人。

## 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200005
inline int read(){
	int a=0,f=1;
	char c=getchar();
	while(c>'9'||c<'0'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		a=a*10+c-'0';
		c=getchar();
	}
	return a*f;
}
struct node{
	int x,y;
	bool operator <(const node &a)const{
		return y<a.y;
	}
}a[N];
int n,m,c,d;
int pp[N],qq[N]; 
priority_queue<node>q1;
priority_queue<int,vector<int>,greater<int> >q2;
bool cmp(int a,int b){
	return a>b;
}
bool cmp1(node a,node b){
	if(a.x!=b.x)return a.x>b.x;
	return a.y>b.y;
}
bool check(int mid){
	int j=1;
	for(int i=1;i<=c;i++){//挑剔的
		while(j<=m&&a[j].x>=pp[i])
			q1.push(a[j]),j++;
		int x=1;
		while(x<=mid&&!q1.empty())
			q1.pop(),x++;
	}
	while(!q1.empty())q2.push(q1.top().y),q1.pop();
	while(j<=m)q2.push(a[j].y),j++;
	for(int i=1;i<=d;i++){//穷的
		int x=1;
		while(x<=mid&&!q2.empty()&&q2.top()<=qq[i])
			q2.pop(),x++;
	}
	int x=0;
	while(!q2.empty())x++,q2.pop();
	if(x<=(n-c-d)*1ll*mid)return 1;//不开long long80
	return 0;
}
int main(){
	// freopen("1.in","r",stdin);
	// freopen("1.out","w",stdout);
	n=read(),m=read(),c=read(),d=read();
	for(int i=1;i<=m;i++)
		a[i].x=read(),a[i].y=read();
	sort(a+1,a+1+m,cmp1);
	for(int i=1;i<=c;i++)pp[i]=read();
	for(int i=1;i<=d;i++)qq[i]=read();
	sort(pp+1,pp+1+c,cmp),sort(qq+1,qq+1+d);//限制最满的是美味度要求最大的，价格最小的
	int l=1,r=m,ans=-1;
	while(l<=r){
		int mid=(l+r)/2;
		if(check(mid))
			ans=mid,r=mid-1;
		else
			l=mid+1;
	}
	printf("%d\n",ans);
	return 0;
}
```
