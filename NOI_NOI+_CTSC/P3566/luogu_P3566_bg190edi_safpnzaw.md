### 题意

给你 $n$ 种颜色的砖块，开头必须是 $p$，结尾必须是 $q$，相邻的不能同色，给出构造方案，无解输出 $0$。

### 分析

首先我们肯定要把每种颜色的数量搞的平均一点。

每次放当前可使用的数量最多的颜色，可以把数量搞的平均一些。

那如果最后倒数第二个只剩 $q$ 了怎么办？

我们可以把 $q$ 在前面优先放，这样就不会出现上面的情况了。

可以搞一个优先队列，第一关键字为砖块数量（大的排前面），第二关键字为是否等于 $q$（等于 $q$ 的排前面）。

然后每次取出前两个元素。

如果前一个颜色和当前数量最多的颜色相同，那就使用第二多的颜色，反之则使用最多的颜色。

注意处理下 $n=1$ 的情况。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,x,cnt=1,sum,st,en,ans[1000100];
struct node{int num,color;};
bool operator<(node a,node b){return a.num==b.num?(a.color!=en):(a.num<b.num);}
priority_queue<node>q;
int main(){
	cin>>n>>st>>en;
	if(n==1)return cin>>x,cout<<(st==1&&en==1&&x==1),0;
	for(int i=1;i<=n;i++){
		cin>>x,sum+=x,i==st&&--x,i==en&&--x;
		if(x<0)return putchar('0'),0;
		else q.push({x,i});
	}ans[1]=st,ans[sum]=en;
	while(q.top().num){
		node a,b;a=q.top(),q.pop(),b=q.top(),q.pop();
		if(ans[cnt]==a.color&&ans[cnt+2]==b.color||ans[cnt]==b.color&&ans[cnt+2]==a.color)return putchar('0'),0;
		if(ans[cnt]==a.color)q.push({a.num,a.color}),q.push({b.num-1,b.color}),ans[cnt+1]=b.color;
		else q.push({a.num-1,a.color}),q.push({b.num,b.color}),ans[cnt+1]=a.color;
		++cnt;
	}for(int i=1;i<=sum;i++)cout<<ans[i],i==sum||(putchar(' '),1);
	return 0;
}
```
