[原题传送门](https://www.luogu.com.cn/problem/P3540)

## Summary

给出数组中每两个数之和，求出数列所有可能的情况。  
保证有解且答案数列中所有数互不相同且为正整数。

## Solution

有点思维含量的题，但是应该达不到紫的难度。

注：下文中用 $a_i$ 表示题中所给序列，$s_i$ 表示最终答案序列。

首先显然可以把给出的 ${a_i}$ 进行排序，并从小到大确定 $s_i$。

然后又显然（不会有人要这个证明吧）排序后：
$$
a_1=s_1+s_2\\
a_2=s_1+s_3\\
$$

那么我们现在想知道 $s_1$ 只需要再知道 $s_2+s_3$ 即可。  
直接枚举 $n^2$ 次肯定不行，不过不难发现，只有 $s_1+s_i$ 有可能比 $s_2+s_3$ 小。

证明如下：

:::info[proof]
假设：$\exist i,j\in (1,n]$ 使得 $s_i+s_j<s_2+s_3$。

不妨设 $i<j$。  
$\because i\ne1$ 且 $j\ne1$。  
$\therefore 2\le i<j $ 即 $2\le i$，$3\le j$。  
$\therefore s_2\le s_i$，$s_3\le s_j$。  
$\therefore s_2+s_3\le s_i+s_j$。

故原假设不成立。
:::

而 $s_1+s_i$ 最多只有 $n-1$ 个。  
所以我们只需枚举前 $n$ 个是否可以为 $s_2+s_3$ 即可。

知道 $s_1$ 后可以很容易推出后面的数字，因为知道 $s_1\sim s_i$ 后，除掉 $s_1\sim s_i$ 两两配对的和，剩下最小的数就是 $s_1+s_{i+1}$。

关于证明，与上方类似，这里不再赘述。

其中维护最小值用 `map` 即可 ~~（我看到有说卡常，但我没吸氧也过了啊）~~，复杂度为 $\Omicron(n^3\log n)$。

## Code

马蜂极丑，不喜勿喷喵！

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353;
const int N=3e2+7;

void read(int &x){
int f=1;x=0;char c=getchar();while(c<'0' || c>'9')(c=='-'?f=-1:1),c=getchar();while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();x=x*f;return ;
}

int a[N*N],ans[N][N];
bool can_[N];
map<int,int> tong,tmp;

int MAIN(){
	int n;read(n);int m=n*(n-1)/2;
	
	for(int i=1;i<=m;i++)read(a[i]),tong[a[i]]++;
	sort(a+1,a+1+m);
	
	if(n==2){
		printf("%d\n",a[1]/2-1+(bool)(a[1]%2));
		for(int i=1;i<=a[1]/2-1+(bool)(a[1]%2);i++)printf("%d %d\n",i,a[1]-i);
		return 0;
	}
	
	//ans[1]+ans[2]=a[1]
	//ans[1]+ans[3]=a[2]
	
//	for(auto it:tong)printf("%d %d\n",it.first,it.second);puts("");
	
	--tong[a[1]]?:tong.erase(a[1]);
	--tong[a[2]]?:tong.erase(a[2]);
	
//	for(auto it:tong)printf("%d %d\n",it.first,it.second);puts("");
	
	tmp=tong;
	
	int cnt=0;
	bool write=1;
	for(int i=3;i<=n;i++){//ans[2]+ans[3]=a[i]
		
		
		if((a[1]+a[2]-a[i])%2 || a[i]==a[i-1])continue;
		ans[i][1]=(a[1]+a[2]-a[i])/2;
		ans[i][2]=a[1]-ans[i][1];
		ans[i][3]=a[2]-ans[i][1];
		
		int p=1;
		bool flag=1;
		tong=tmp;
		--tong[a[i]]?:tong.erase(a[i]);
		
		if(ans[i][1]<=0 || ans[i][2]<=0 || ans[i][3]<=0 || ans[i][3]<=ans[i][2] || ans[i][2]<=ans[i][1])continue;
		
//		for(auto it:tong)printf("%d %d\n",it.first,it.second);puts("");
		
		for(int j=4;j<=n&&flag;j++){//ans[j]=a[p]-ans[1]
			
//			while(!tong[a[++p]]);
//			ans[i][j]=a[p]-ans[i][1];
//			tong[a[p]]--;

			int tt=tong.begin()->first;
			ans[i][j]=tt-ans[i][1];
			--tong[tt]?:tong.erase(tt);
			
			if(ans[i][j]<=ans[i][j-1]){flag=0;continue;}

			
			for(int k=2;k<j;k++){
				auto it = tong.find(ans[i][k]+ans[i][j]);
				if(it==tong.end() || it->second==0){flag=0;break;}
				--tong[ans[i][k]+ans[i][j]]?1:(tong.erase(it),1);
			}
		}
		
		if(flag){
			cnt++;
			can_[i]=1;
		}
	}
	
	printf("%d",cnt);
	for(int i=1;i<=n;i++)if(can_[i]&&(puts(""),1))for(int j=1;j<=n;j++)printf("%d ",ans[i][j]);
	
	return 1;
}

int main(){
	//freopen("test.in","r",stdin);
	//freopen("test.out","w",stdout);
	int Test_Time=1;
	//read(Test_Time);
	//多测要清空！多测要清空！多测要清空！
	while(Test_Time--)MAIN();
	return 0;
}

```

:::
