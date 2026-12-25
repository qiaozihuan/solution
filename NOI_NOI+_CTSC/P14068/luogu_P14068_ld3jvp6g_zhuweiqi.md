考虑 dp，发现设塔为状态的话后效性难以处理，于是转而设飞机为状态。原问题可以转化为：有一架飞机从左往右飞，飞机有两个状态，$0$ 表示接下来向前飞一格的同时向上飞一格，$1$ 表示向下飞一格，状态 $1$ 可以随时转移到状态 $0$，而状态 $0$ 必须在当前位置处于一根桅杆的顶端时才能转移到状态 $1$，答案即为最后状态 $1$ 的最大值。令 $X=10^6$ 为 $x$ 的值域，$N=A+B+M$，则时间复杂度为 $O(NX)$。

可以对 $x$ 进行离散化，因此转移略微有些复杂。令 $f_{i,h,o}$ 表示当前高度为 $h$，飞机状态为 $o$ 的情况下的答案，首先初始化：$f_{1,h,0}=f_{i,0,1}=0$，其余的 $f$ 均赋值为一个极小值。令 $cha$ 为两个 $x$ 的差值，则有：

1. 飞机状态未改变的转移：$f_{i,h,0}=f_{i-1,h-cha,0}$，$f_{i,h,1}=f_{i-1,h+cha,1}$。

2. 飞机状态由 $1$ 变 $0$ 的转移：$f_{i,h,0}=max_{k=i-cha}^{i+cha}f_{i-1,k,1}$。

3. 飞机状态由 $0$ 变 $1$ 的转移（当且仅当当前位置有桅杆且设其高度为 $ch$）：$f_{i,ch,1}=f_{i,ch,0}$。

4. 当前飞机状态由 $1$ 变 $0$ 的转移：$f_{i,h,0}=f_{i,h,1}$。

5. 当前位置的塔的贡献统计。

细节：

1. 需要注意数组越界问题。
2. 实现转移 $2$ 的时候用单调队列即可做到线性。
3. 由于 $f_i$ 只与 $f_{i-1}$ 有关系，可以滚动数组优化空间。
4. 找当前位置的塔和桅杆可以用双指针实现。

最终的时间复杂度为 $O(NH)$（令 $H=10^4$ 为 $h$ 的值域），空间复杂度为 $O(N)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2005,inf=1e18,H=10002;
int f[H][2][2],s[N*3],pq[H];
struct node{
	int x,f,h,op;
}a[N<<1],c[N];
bool cmp(node x,node y){return x.x<y.x;}
signed main(){
	int n1,n2,n,m=0;
	cin>>n1>>n2>>n;
	for(int i=1;i<=n1;i++){
		cin>>a[i].x>>a[i].f>>a[i].h;
		a[i].op=1;s[++m]=a[i].x;
	}
	for(int i=n1+1;i<=n1+n2;i++){
		cin>>a[i].x>>a[i].f>>a[i].h;
		a[i].op=-1;s[++m]=a[i].x;
	}
	for(int i=1;i<=n;i++){
		cin>>c[i].x>>c[i].h;
		s[++m]=c[i].x;
	}
	sort(s+1,s+1+m);
	m=unique(s+1,s+1+m)-s-1;
	sort(c+1,c+1+n,cmp);
	sort(a+1,a+1+n1+n2,cmp);
	int i=1,j=1;
	for(int i=0;i<H;i++) f[i][0][0]=f[i][0][1]=f[i][1][0]=f[i][1][1]=-inf;
	for(int k=1;k<=m;k++){
		while(i<=n1+n2 && a[i].x<s[k]) i++;
		while(j<=n && c[j].x<s[k]) j++;
		int l=0,r=0,cha=s[k]-s[k-1],head=1,tail=0;
		for(int h=0;h<H;h++){
			f[h][0][k&1]=f[h][1][k&1]=-inf;
			while(r<H && r<=h+cha){
				while(head<=tail && f[pq[tail]][1][k&1^1]<f[r][1][k&1^1]) tail--;
				pq[++tail]=r;
				r++;
			}
			while(head<=tail && pq[head]<h-cha) head++;
			if(h==0) f[h][1][k&1]=max(0ll,f[pq[head]][1][k&1^1]);
			if(k==1) f[h][0][k&1]=0;
			if(h>=cha) f[h][0][k&1]=max(f[h][0][k&1],f[h-cha][0][k&1^1]);
			if(h+cha<H) f[h][1][k&1]=max(f[h][1][k&1],f[h+cha][1][k&1^1]);
			f[h][0][k&1]=max(f[h][0][k&1],f[pq[head]][1][k&1^1]);
			f[h][0][k&1]=max(f[h][0][k&1],f[h][1][k&1]);
			if(a[i].x==s[k]){
				f[h][0][k&1]+=a[i].op*a[i].f*min(h,a[i].h);
				f[h][1][k&1]+=a[i].op*a[i].f*min(h,a[i].h);
			}
		}
		if(c[j].x==s[k]) f[c[j].h][1][k&1]=max(f[c[j].h][1][k&1],f[c[j].h][0][k&1]);
	}
	int ans=0;
	for(int h=0;h<H;h++) ans=max(ans,f[h][1][m&1]);
	cout<<ans;
	return 0;
}
```

吐槽：笔者一开始将 $h$ 也离散化做到 $O(N^2)$，发现 STL 常数太大根本过不去，暴力枚举 $h$ 反而跑得飞快。

另外本题 corner case 较多，欢迎各位读者质疑或 hack 笔者的做法。
