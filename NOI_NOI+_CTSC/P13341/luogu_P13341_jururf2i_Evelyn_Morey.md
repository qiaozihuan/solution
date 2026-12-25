好玩，但是建议降蓝。

我们充分发扬人类智慧。

我们发现原来的要求可以等效为任意两个部分的并集去掉任意一个重复的数后都存在一个部分是其子集。

考虑 $n$ 个数完成 $n$ 个人，发现只要每个人都少取一个数且少取的数不一样那么这 $n$ 个人就是合法的，具体地：

```cpp
0,1,2,3
0,1,2,4
0,1,3,4
0,2,3,4
1,2,3,4
```

我们用 $0,1,2,3,4$ 这五个数就完成了五个人。

但是因为不同的值之间这种取数情况不兼容，也就是说我们必须用这种方式填满这几个人直到取到了 $12$ 个数。

因此我们发现我们有以下 $6$ 种方式：

* 用 $13$ 个数完成 $13$ 个人

* 用 $14$ 个数完成 $7$ 个人

* 用 $15$ 个数完成 $5$ 个人

* 用 $16$ 个数完成 $4$ 个人

* 用 $18$ 个数完成 $3$ 个人

* 用 $12$ 个数完成 $1$ 个人

考虑用背包找到最优匹配方式，发现仅能获得 $66$ 分。

考虑找到更多的分配方式，发现我们上面的构造方式本质是在数中选择 $1$ 个不取，经过手玩和简单证明后发现可以考虑 $2$ 个甚至 $3$ 个不取，因此发现了其它做法：

* 用 $16$ 个数完成 $28$ 个人

* 用 $18$ 个数完成 $15$ 个人

* 用 $21$ 个数完成 $35$ 个人

将这 $3$ 种做法加入背包后发现可以获得 $100$ 分。

注：肯定还有更优做法，但是主播太懒了（

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[100010],b[100010],f[100010],ans,fm[100010],cnt,num;
vector<int>c[100]; 
void solve(int tmp){
	if(tmp==1){
		for(int i=1;i<=12;i++)c[num+1].push_back(cnt++);
	}
	else if(tmp==28){
		int res=1;
		for(int i=0;i<=7;i++){
			for(int j=i+1;j<=7;j++){
				for(int k=0;k<=7;k++){
					if(k==i||k==j)continue;
					c[num+res].push_back(cnt+k);
					c[num+res].push_back(cnt+k+8);
				}
				res++;
			}
		}
		cnt+=16;
	}
	else if(tmp==15){
		int res=1;
		for(int i=0;i<=5;i++){
			for(int j=i+1;j<=5;j++){
				for(int k=0;k<=5;k++){
					if(k==i||k==j)continue;
					c[num+res].push_back(cnt+k);
					c[num+res].push_back(cnt+k+6);
					c[num+res].push_back(cnt+k+12);
				}
				res++;
			}
		}
		cnt+=18;
	}
	else if(tmp==35){
		int res=1;
		for(int i=0;i<=6;i++){
			for(int j=i+1;j<=6;j++){
				for(int k=j+1;k<=6;k++){
					for(int l=0;l<=6;l++){
						if(l==i||l==j||l==k)continue;
						c[num+res].push_back(cnt+l);
						c[num+res].push_back(cnt+l+7);
						c[num+res].push_back(cnt+l+14);
					}
					res++;
				}
			}
		}
		cnt+=21;
	}
	else{
		for(int i=1;i<=12/(tmp-1);i++){
			for(int j=1;j<=tmp;j++){
				for(int k=0;k<tmp;k++){
					if(k+1==j)continue;
					c[num+j].push_back(cnt+k);
				}
			}
			cnt+=tmp;
		}
	}
	num+=tmp;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>m,n=9;
	a[1]=13,b[1]=13;
	a[2]=14,b[2]=7;
	a[3]=15,b[3]=5;
	a[4]=16,b[4]=4;
	a[5]=18,b[5]=3;
	a[6]=12,b[6]=1;
	a[7]=16,b[7]=28;
	a[8]=18,b[8]=15;
	a[9]=21,b[9]=35;
	for(int i=1;i<=m;i++)f[i]=100000;
	for(int i=1;i<=n;i++){
		for(int j=0;j+b[i]<=m;j++){
			if(f[j]+a[i]<f[j+b[i]]){
				f[j+b[i]]=f[j]+a[i];
				fm[j+b[i]]=j;
			}
		}
	}
	int tmp=m;
	while(tmp!=0){
		solve(tmp-fm[tmp]);
		tmp=fm[tmp];
	}
	for(int i=1;i<=m;i++){
		for(int j=0;j<12;j++)cout<<c[i][j]<<" ";
		cout<<"\n";
	}
	return 0;
}
```
