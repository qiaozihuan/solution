### 题意

你要重新排列一个颜色序列，问能否使每个颜色下标的平均值是全局的平均值。

### 做法

- $n$ 是偶数

这个比较简单，考虑全局平均数是个分母为 $2$ 的奇数啊，那假设一个颜色出现次数为奇数，怎么可能平均值为分母为 $2$ 的分数呢？

所以一定要所有颜色出现次数都是偶数。

构造是简单的，直接造一个回文串即可。

- $n$ 是奇数

首先显然的是若有大于一个颜色只出现一次，无解。

关键性质，此时一定有奇数种颜色出现奇数次。

考虑平均数落在中点上，首先若有一个颜色出现一次则一定放在中点上。没有的话我们把一个出现次数为奇数的颜色放在中点上。

那现在我们有偶数个颜色出现次数为奇数。

记中间点为 $mid$，有 $x$ 个颜色出现次数为奇数。我们声称，一定可以用 $[mid+1,mid + \frac{3}{2} x +1]$ 和 $[mid-1,mid - \frac{3}{2} x -1]$ 这两端区间将所有出现次数为奇数颜色转化成出现次数为偶数的。

然后你尝试手推，或者直接对脑电波，我们的可以得到一组通解，记 $cnt$ 为 $\frac{x}{2}$，然后对于每个 $1\le i \le cnt$，$mid+i$，$mid+i+cnt$，$mid-2 \times i-cnt$ 放同一个数，$mid-i$，$mid-3\times cnt+ 2\times i - 1$，$mid+ 3\times cnt - i + 1$ 放同一个数，你手模一下发现这样刚好放满了。

然后剩下的偶数还是直接构造回文串。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define lowbit(x) (x&(-x))
//#define int long long
bool MS;
bool MT;
int a[1000001],h[1000001],b[1000001],c[1000001];
void solve(){
	int n,k;
	scanf("%d %d",&n,&k);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		h[a[i]]++;
	}
	int flag=0,flag2=0;
	for(int i=1;i<=k;i++){
		if(h[i]&1)flag++;
		if(h[i]==1)flag2++;
	}
	if(n%2==0){
		if(!flag){
			puts("YES");
			for(int i=1;i<=k;i++){
				for(int j=1;j<=h[i]/2;j++)printf("%d ",i);
			}
			for(int i=k;i>=1;i--){
				for(int j=1;j<=h[i]/2;j++)printf("%d ",i);
			}
			puts("");
		}else puts("NO");
	}else{
		if(flag2>1){
			puts("NO");
		}else if((flag&1)&&flag-1<=n/3){
			puts("YES");
			int id=0;
			for(int i=1;i<=k;i++){
				if(h[i]==1)id=i;
			}
			vector<int>nd; 
			if(id==0){
				for(int i=1;i<=k;i++){
					if(h[i]&1){
						id=i;
						break;
					}
				}
			}
			h[id]--;
			flag--;
			flag=flag/2*3;
			for(int i=1;i<=k;i++){
				if(h[i]&1){
					nd.push_back(i);
					h[i]-=3;
				}
			}
			int idx=0;
			for(int i=1;i<=flag/3;i++){
				b[i]=nd[idx];
				b[flag-2*i+1]=nd[idx];
				c[flag-i+1]=nd[idx];
				idx++;
			}
			for(int i=1;i<=flag/3;i++){
				c[i]=nd[idx];
				c[i+flag/3]=nd[idx];
				b[2*i+flag/3]=nd[idx];
				idx++;
			}
			for(int i=1;i<=k;i++){
				for(int j=1;j<=h[i]/2;j++)printf("%d ",i);
			}
			for(int i=flag;i>=1;i--)printf("%d ",b[i]);
			printf("%d ",id);
			for(int i=1;i<=flag;i++)printf("%d ",c[i]); 
			for(int i=k;i>=1;i--){
				for(int j=1;j<=h[i]/2;j++)printf("%d ",i);
			}
			puts("");
		}else{
			puts("NO");
		}
	}
	for(int i=1;i<=k;i++){
		h[i]=0;
	}
}
signed main(){
//    ios::sync_with_stdio(0);
//    cin.tie(0);cout.tie(0);
	int T=1;
	scanf("%d",&T);
	while(T--)solve();
	cerr<<"Memory:"<<(&MS-&MT)/1048576.0<<"MB Time:"<<clock()/1000.0<<"s\n";
}
/*
1
13 5
1 1 1 2 2 2 3 3 3 4 4 4 5


*/ 
```
