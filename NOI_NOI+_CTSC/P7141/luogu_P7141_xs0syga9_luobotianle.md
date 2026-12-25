逆天构造。

首先我们可以发现，对于一个 $n$，每一列最多能放的棋子个数为 $ \lceil \frac{n}{2} \rceil$ 个，多于这个数连这一行都无法保证不相邻，直接 $\texttt{NO}$ 即可；

所以我们很容易想出一种做法：判断第一列的棋子是从 $1$ 开始还是从 $2$ 开始放，然后交替放置即可。

但这样的话显然不对。考虑这组数据：
```
5 4
3 1 1 3
```

有解为：

```
1001
0100
1001
0010
1001
```

然而，交替的方法会输出 $\texttt{NO}$。究其原因，是因为在 $n$ 为奇数时，当 $a_i$ 为 $\lfloor \frac{n}{2} \rfloor + 1$ 时，第 $i$ 列的放法只有一种。

所以，我们可以分为以下几种情况讨论：

1. $n$ 为偶数。此时直接交替构造即可。
2. $n$ 为奇数，但没有任何一列的棋子个数为 $\lfloor \frac{n}{2} \rfloor + 1$。同样直接交替构造。
3. $n$ 为奇数，但存在相邻两列棋子个数均为 $\lfloor \frac{n}{2} \rfloor + 1$。此时无解。
4. $n$ 为奇数，存在某几个不相邻的列的棋子个数为 $\lfloor \frac{n}{2} \rfloor + 1$。

前三种情况都很好构造，问题出在第 $4$ 种上。

如果这些棋子个数为 $\lfloor \frac{n}{2} \rfloor + 1$ 的列中不存在 $i,j(i>j)$ 使 $i-j \equiv 1 \pmod 2$，那么只要我们将必须要“顶满”的行先放好，剩下的循环构造即可；

但如果存在 $i,j(i>j)$，$i-j \equiv 1 \pmod 2$，此时第 $i$ 行与第 $j$ 行都要顶满，但奇偶性不同，所以我们要用中间的几行来调整一下奇偶性；

具体地，在中间的几行，我们放棋子时，能不交替就不交替；如果到最后仍然无法排出可行解，输出 $\texttt{NO}$ 就可以了。

最后处理一下两边的散列即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=305;
int n,m,a[N];
bool ism[N];
bool b[N][N];
vector<int> mm;
int main(){
	cin>>n>>m;
	int maxn=n/2+(n%2);
	for(int i=1;i<=m;i++){
		cin>>a[i];
		if(a[i]>maxn)return puts("No"),0;//太多了 
	}
	if(n%2==0){//case 1：n为偶数 
		puts("Yes");
		for(int j=1,f=1;j<=m;j++,f=3-f){
			for(int i=f;i<=n&&a[j];i+=2,a[j]--){
				b[i][j]=1;
			}
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				cout<<b[i][j];
			}
			cout<<"\n";
		}
	}
	else{
		for(int i=1;i<=m;i++){
			if(a[i]==maxn)ism[i]=1,mm.push_back(i);
			if(ism[i]==1&&ism[i-1]==1)return puts("No"),0;//case 3：相邻两列均顶满，无解 
		}
		if(mm.empty()){//case 2：没有顶满列 
			puts("Yes");
			for(int j=1,f=1;j<=m;j++,f=3-f){
				for(int i=f;i<=n&&a[j];i+=2,a[j]--){
					b[i][j]=1;
				}
			}
			for(int i=1;i<=n;i++){
				for(int j=1;j<=m;j++){
					cout<<b[i][j];
				}
				cout<<"\n";
			}
			return 0;
		}
		for(int j=1;j<=m;j++){
			if(ism[j]){
				for(int i=1;i<=n;i+=2){
					b[i][j]=1;
				}
			}
		}
		for(int i=1;i<mm.size();i++){
			int d=mm[i]-mm[i-1];
			if(d&1){// case 4-1：相邻两顶满列差为奇数，尝试调整奇偶性 
				int lst=mm[i-1],now=mm[i];
				for(int k=lst+1;k<now;k++){
					int t,j;
					for(t=1,j=n-(((k-lst)&1)^1);t<=a[k]&&j>0;t++,j-=2){
						if(b[j][k-1]||b[j][k+1])break;
						b[j][k]=1;
					}
					for(j=((k-lst)&1)+1;t<=a[k];t++,j+=2){
						if(b[j][k-1]||b[j][k+1]){
							return puts("No"),0;
						}
						b[j][k]=1;
					}
				}
			}
			else{//case 4-2：差为偶数，直接循环构造 
				for(int j=mm[i-1]+1,f=2;j<mm[i];j++,f=3-f){
					for(int i=f;i<=n&&a[j];i+=2,a[j]--){
						if(i>n)break;
						b[i][j]=1;
					}
				}
			}
		}
		for(int j=mm[0]-1,f=2;j>=1;j--,f=3-f){//构造第一列到第一个顶满列间的位置 
			for(int i=f;i<=n&&a[j];i+=2,a[j]--){
				if(i>n)break;
				b[i][j]=1;
			}
		}
		for(int j=mm[mm.size()-1]+1,f=2;j<=m;j++,f=3-f){//最后一个顶满列到最后一列 
			for(int i=f;i<=n&&a[j];i+=2,a[j]--){
				if(i>n)break;
				b[i][j]=1;
			}
		}
		puts("Yes");
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				cout<<b[i][j];
			}
			cout<<"\n";
		}
	}
	return 0;
}
```
