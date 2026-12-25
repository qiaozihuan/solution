前言：一开始看错题了，相邻说的是紧紧挨着，中间有 $0$ 的话是不行的。  

一开始还以为是个图论题，结果观察数据范围得出 $r \times c \leq 400$。  

那么 $\min(r,c) \leq 20$，这显然是一个状压 dp 的范围。不妨把短的那条边竖着摆，那么这条边上的信息我们是可以状态压缩记录的。    
设状态 $f[i][S][0/1]$ 表示到第 $i$ 个格子，上一列状态数为 $S$，且当前上方的那一个选了没有。  
转移如下：  
1. 如果选择当前这个，那么要求它的左边和上面都没被选择。  
2. 如果不选择当前这个，那么没有任何要求，不选完之后把状态调整一下。

还有最后一点，到下一列的时候，最后一个状态 $0/1$ 已经没有用了，需要把他们重新归为 $0$，也就是未选择的状态。   

方案数的话，在统计最大值的时候顺便记录一下就行了，代码里写了结构体。  
和我的代码说去吧。 
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=20, P=998244353, M=405, inf=1e9;
void add(int &a, int b) {
	a=(a+b)%P;
}
struct Dat{
	int f, g;
	Dat() {
		f=-inf; g=0;
	}
	Dat(int _f, int _g) {
		f=_f, g=_g;
	}
};
void upd(Dat &a, Dat b, int val) {
	b.f+=val;
	if(b.f>a.f) a=b;
	else if(b.f==a.f) a.g=(a.g+b.g)%P;
}
Dat f[2][(1<<N)+5][2];
int r, c;
char s[M][M], t[M][M];
int main() {
	scanf("%d %d", &r, &c);
	for(int i=1; i<=r; i++)
		scanf("%s", s[i]+1);
	if(r<c) {
		for(int i=1; i<=r; i++)
			for(int j=1; j<=c; j++)
				t[j][i]=s[i][j];
		for(int i=1; i<=c; i++)
			for(int j=1; j<=r; j++)
				s[i][j]=t[i][j];
		swap(r, c);
	}
	
	int o=1;
	f[0][0][0]=Dat{0, 1};
	for(int i=1; i<=r; i++) {
		for(int j=1; j<=c; j++) {
			for(int S=0; S<(1<<c); S++) {
				f[o][S][0]=f[o][S][1]=Dat{-inf, 0};
				if(s[i][j]=='0') {
					if((S>>(j-1))&1) {
					} else {
						upd(f[o][S][0], f[o^1][S][1], 0);
						upd(f[o][S][0], f[o^1][S][0], 0);
						upd(f[o][S][0], f[o^1][S|(1<<(j-1))][1], 0);
						upd(f[o][S][0], f[o^1][S|(1<<(j-1))][0], 0);
					}
				} else if(s[i][j]=='2') {
					if((S>>(j-1))&1) {
						upd(f[o][S][1], f[o^1][S^(1<<(j-1))][0], 0);
					} else {
					}
				} else if(s[i][j]=='1') {
					if((S>>(j-1))&1) {
						upd(f[o][S][1], f[o^1][S^(1<<(j-1))][0], 1);
					} else {
						upd(f[o][S][0], f[o^1][S][1], 0);
						upd(f[o][S][0], f[o^1][S][0], 0);
						upd(f[o][S][0], f[o^1][S|(1<<(j-1))][1], 0);
						upd(f[o][S][0], f[o^1][S|(1<<(j-1))][0], 0);
					}
				}
			}
			o^=1;
		}
		
		for(int S=0; S<(1<<c); S++) {
			f[o][S][0]=f[o][S][1]=Dat{-inf, 0};
			upd(f[o][S][0], f[o^1][S][0], 0);
			upd(f[o][S][0], f[o^1][S][1], 0);
		}
		o^=1;
	}
	Dat ans=Dat{-inf, 0};
	for(int S=0; S<(1<<c); S++)
		upd(ans, f[o^1][S][0], 0),
		upd(ans, f[o^1][S][1], 0);
	printf("%d %d\n", ans.f, ans.g);
	return 0;
}
```
