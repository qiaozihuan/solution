感觉 Div.2 的最后一题推式子挺不好玩，这道题反倒有趣，不知道为什么这道题为什么通过人数小于最后一题，可能是因为最后一题很多人直接瞪出来了结论？

我们来考虑这道题，先考虑简单版本，我们可以先将整体翻转一次，询问一次整体，如果是 $n-1$ 说明坏掉的灯没有发光，直接二分去找即可，反之再翻转一次，此时其必然是唯一发光的，直接二分去找即可，总次数 $2+1+9=12$ 次。

同理的，我们先套简单版本的方法，第一次翻转后若两者都不发光，二分去找两个即可，都发光，再翻转一次，是唯二两个发光的，二分去找两个即可。这两种情况的总操作次数至多是 $2+1+9+9=21$ 次。

来考虑另外的情况，即一个不发光，一个发光的情况，这种情况可以先找到不发光的那一个，然后翻转整体，查询得到发光的灯在不发光的灯那一边，二分即可，然后操作总次数是 $2+9+1+1+9=22$ 次。

考虑优化，发现瓶颈在于以知道关于在不发光的灯的左边还是右边的一次查询，考虑把它优化掉插进二分过程中，发现可以二分时询问不包含不发光灯的一边，这样二分次数不变，多余的一次询问被优化掉。

总次数 $2+9+1+9=21$ 次。

**Code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define maxn 200001
int n,x,mode;
vector<int>ans;
void find(int l,int r,int sum,int mode){
	if(r-l+1==sum){
		if(r==l)ans.push_back(l);
		else ans.push_back(l),ans.push_back(r);
		return;
	}
	int mid=(l+r)>>1;
	printf("2 %lld %lld",l,mid); cout<<endl;
	scanf("%lld",&x); 
	if(mode==1){
		if(sum==2){
			if(x==mid-l-1){
				find(l,mid,2,1);
			}
			else if(x==mid-l){
				find(l,mid,1,1);
				find(mid+1,r,1,1);
			}
			else find(mid+1,r,2,1);
		}
		else if(sum==1){
			if(x==mid-l){
				find(l,mid,1,1);
			}
			else find(mid+1,r,1,1);
		}
	}
	else if(mode==2){
		if(sum==2){
			if(x==2)find(l,mid,2,2);
			else if(x==1)find(l,mid,1,2),find(mid+1,r,1,2);
			else find(mid+1,r,2,2);	
		}
		else{
			if(x==1)find(l,mid,1,2);
			else find(mid+1,r,1,2);
		}
	}
	return;
}
void find_ex(int l,int r,int sum,int mode){
	if(l==r){
		ans.push_back(l);
		return;
	}
	if(r-l+1==2&&ans[0]>=l&&ans[0]<=r){
		ans.push_back(l+r-ans[0]);
		return;
	}
	int mid=(l+r)>>1;
	if(mid>=ans[0]){
		printf("2 %lld %lld",mid+1,r); cout<<endl;
		scanf("%lld",&x);
		if(x==1)find(mid+1,r,1,2);
		else find_ex(l,mid,1,2);
	}
	else{
		printf("2 %lld %lld",l,mid); cout<<endl;
		scanf("%lld",&x);
		if(x==1)find(l,mid,1,2);
		else find_ex(mid+1,r,1,2);
	}
}
void solve(){
	ans.clear();
	scanf("%lld",&n);
	if(n==2){
		printf("3 1 2"); cout<<endl;
		return;
	}
	printf("1 1 %lld",n); cout<<endl;
	printf("2 1 %lld",n); cout<<endl;
	scanf("%lld",&x);
	if(x==n-2){
		find(1,n,2,1);
	} 
	else if(x==n){
		printf("1 1 %lld",n); cout<<endl;
		find(1,n,2,2);
	}
	else
	{
		
		find(1,n,1,1);
		printf("1 1 %lld",n); cout<<endl;
		find_ex(1,n,1,2);
	}
	printf("3 %lld %lld",min(ans[0],ans[1]),max(ans[0],ans[1])); cout<<endl;
	return;
}
signed main(){
	int T;
	scanf("%lld",&T);
	while(T--)solve();
	return 0;
}
```
