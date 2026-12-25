题目大意：有 $n$ 本书，现在需要把它们放进一个三层书柜。定义书柜总高度为每层中的书高度最大值的总和，厚度为每层中的书厚度之和的最大值，求书柜高度与厚度乘积的最小值。

定义状态 $f_{i,l_1,l_2,l_3}$ 表示已经放了 $i$ 本书且当前三层的厚度分别为 $l_1,l_2,l_3$ 时书柜高度的最小值。

为了避免麻烦，我们将书的高度从大到小排序，这样可以使层高等于该层第一本书的高度。

我们假设这本书被放在第一层。那么：如果这本书是第一层的第一本书，那么总高度 $f_{i,l_1,l_2,l_3}$ 相较于放之前的  $f_{i-1,l_1-t_i,l_2,l_3}$ 增加了 $h_i$，即 $f_{i,l_1,l_2,l_3}=\min(f_{i,l_1,l_2,l_3},f_{i-1,l_1-t_i,l_2,l_3}+h_i)$；否则总高度不变，即 $f_{i,l_1,l_2,l_3}=\min(f_{i,l_1,l_2,l_3},f_{i-1,l_1-t_i,l_2,l_3})$。这本书被放在其他层同理。

但是这样空间复杂度有点高，我们要考虑优化。可以发现，对于前 $i$ 本书，$l_1+l_2+l_3$ 为定值，也就是前 $i$ 本书的厚度之和。那么我们处理出前 $i$ 本书的厚度之和 $s_i$，就可以得到 $l_3=s_i-l_1-l_2$。这样就可以减少一维。我们再使用滚动数组，就可以通过了。

```c++
#include<bits/stdc++.h>
using namespace std;
#define nowf f[i%2][l[1]][l[2]]
#define nf f[n%2][l[1]][l[2]]
#define fir a[i].first
#define sec a[i].second

// 为了避免 i-1<0，由于 i-1 与 i+1 奇偶性相同，我们在用滚动数组时将 (i-1)%2 替换为 (i+1)%2 

const int N=2102,M=72,A=0x3f,B=0x3f3f3f3f;
pair<int,int> a[M];
int f[2][N][N];
int l[3];
int sum[M];
int i;

void dp(int id,int fst1,int fst2){ // 偷懒（逃 
	int lst=f[(i+1)%2][l[1]-sec*fst1][l[2]-sec*fst2];
	if(l[id]>=sec){
		if(l[id]==sec) nowf=min(nowf,lst+fir); // 该层厚度就是书厚度->这本书为该层第一本书->书高度就是层高 
		else nowf=min(nowf,lst);
	} 
}

bool cmp(pair<int,int>a,pair<int,int> b){
	return a.first>b.first;
}

int main(){
	memset(f,A,sizeof(f));
	f[0][0][0]=0;
	int n;cin>>n;
	for(i=1; i<=n; i++) cin>>fir>>sec;
	sort(a+1,a+1+n,cmp);
	for(i=1; i<=n; i++){
		sum[i]=sum[i-1]+sec;
		memset(f[i%2],A,sizeof(f[i%2])); // 记得清空 OvO 
		for(l[1]=0; l[1]<=sum[i]; l[1]++){
			for(l[2]=0; l[2]<=sum[i]; l[2]++){
				l[0]=sum[i]-l[1]-l[2]; // 算出第三层层高 
				if(l[0]<0) continue;
				dp(1,1,0);dp(2,0,1);dp(0,0,0); // 状态转移 
			}
		}
	}
	int ans=B;
	for(l[1]=1; l[1]<=sum[n]; l[1]++){
		for(l[2]=1; l[2]<=sum[n]; l[2]++){
			l[0]=sum[n]-l[1]-l[2];
			if(l[0]<=0 || nf==B) continue;
			int mx=-1;for(int i=0; i<3; i++) mx=max(mx,l[i]);
			ans=min(ans,mx*nf);
		}
	}
	cout<<ans;
	return 0;
}
```
