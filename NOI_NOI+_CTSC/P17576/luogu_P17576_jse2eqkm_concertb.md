贡献一篇人类题解，赛时由于奇偶反了直接爆炸。

我们有 $3$ 对相对面，每对相对面的黑色面的数量 $c \in \{0,1,2\}$。每个盒子由 $3$ 对相对面的黑面数量多重集 $(c_1, c_2, c_3)$ 唯一决定。排序后，仅有 $10$ 种类型。

:::info[箱子类型]{open}
0. $(0,0,0)$
1. $(0,0,1)$*
2. $(0,0,2)$
3. $(0,1,1)$*
4. $(0,1,2)$*
5. $(0,2,2)$
6. $(1,1,1)$
7. $(1,1,2)$*
8. $(1,2,2)$*
9. $(2,2,2)$

注：标 `*` 的类型可以转换奇偶。
:::

当选择其中一对相对面作为盒子的上下面时，其余两对相对面可以自由摆放。

记 $s=c_a+c_b,d=c_a-c_b$，此时 $d$ 可以任意取 $+d$ 或 $-d$。

合法条件如下：

1. 设询问区间长 $K$，$K$ 是偶数。
2. 所有盒子的侧面黑色面总和为 $2K$，即 $\sum s=2K$。
3. 左右与前后面的差值和为 $0$，即 $\sum d=0$。

注意到 $s-d=2c_b \equiv 0\pmod 2$，即奇偶性相同。于是 $|d|=1$ 的数量 $m$ 是偶数。

部分箱子在切换摆放方向时，侧面黑块数会在奇数和偶数之间切换（包括类型 $1, 3, 4, 7, 8$）。

我们分两个情况讨论：

偶数：所有箱子都提供偶数个黑块。

算出偶数换偶数能达到的上下界。
```cpp
		int bs=2*(c[3]+c[4]+c[6]+c[7])+4*(c[5]+c[8]+c[9]);
		int mn=bs-2*c[5],mx=bs+2*c[2];
```

由于每次调整都是在偶数之间切换，即使 $2K$ 落在了 $[mn, mx]$ 之间，还必须满足 $(c[4] + K - bs / 2)$ 为偶数时，该偶数域构造才合法。

```cpp
		if(mn<=2*k&&2*k<=mx)
			if((c[4]+(k-bs/2))%2==0){
				cout<<"Yes"<<endl;
				continue;
			}
```

奇数：至少有两只箱子以提供奇数个侧面黑块的姿态摆放，此时提供奇数面箱子的数量也必须是偶数。

同样算出上下界，但是此时的变化是连续的，也即是说只要 $2K \in [mn,mx]$ 间都行。

```cpp
			int mn=c[3]+c[4]+2*(c[5]+c[6]+c[7])+3*c[8]+4*c[9],c1=c[3]+c[4]+c[8];
			int mx=c[1]+2*(c[2]+c[3]+c[6])+3*(c[4]+c[7])+4*(c[5]+c[8]+c[9]),c2=c[1]+c[4]+c[7];
			if(c1>=2)	mn+=c1%2;
			else	if(c1==1)	mn++;
			else	mn+=2;
			if(c2>=2)	mx-=c2%2;
			else	if(c2==1)	mx--;
			else	mx-=2;
			if(mn<=2*k&&2*k<=mx){
				cout<<"Yes"<<endl;
				continue;
			}
```

复杂度 $O(n)$ 显然，带一个 $10$ 的常数。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+5;
clock_t Start;
int n,q;
inline int tp(const array<int,3>& c){
	if(c[0]==0&&c[1]==0&&c[2]==0)	return 0;
	if(c[0]==0&&c[1]==0&&c[2]==1)	return 1;
	if(c[0]==0&&c[1]==0&&c[2]==2)	return 2;
	if(c[0]==0&&c[1]==1&&c[2]==1)	return 3;
	if(c[0]==0&&c[1]==1&&c[2]==2)	return 4;
	if(c[0]==0&&c[1]==2&&c[2]==2)	return 5;
	if(c[0]==1&&c[1]==1&&c[2]==1)	return 6;
	if(c[0]==1&&c[1]==1&&c[2]==2)	return 7;
	if(c[0]==1&&c[1]==2&&c[2]==2)	return 8;
	if(c[0]==2&&c[1]==2&&c[2]==2)	return 9;
	assert(0);
	return -1;
}
array<array<int,10>,N> pre;
signed Main(){
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		assert(s.size()==6);
		array<int,3> c;
		c[0]=(s[0]=='B')+(s[1]=='B');
		c[1]=(s[2]=='B')+(s[3]=='B');
		c[2]=(s[4]=='B')+(s[5]=='B');
		sort(c.begin(),c.end());
		int id=tp(c);
		for(int j=0;j<10;j++)
			pre[i][j]=pre[i-1][j];
		pre[i][id]++;
	}
	while(q--){
		int l,r;
		cin>>l>>r;
		int k=r-l+1;
		if(k&1){
			cout<<"No"<<endl;
			continue;
		}
		array<int,10> c;
		for(int i=0;i<10;i++)
			c[i]=pre[r][i]-pre[l-1][i];
		int bs=2*(c[3]+c[4]+c[6]+c[7])+4*(c[5]+c[8]+c[9]);
		int mn=bs-2*c[5],mx=bs+2*c[2];
		if(mn<=2*k&&2*k<=mx)
			if((c[4]+(k-bs/2))%2==0){
				cout<<"Yes"<<endl;
				continue;
			}
		if(c[1]+c[3]+c[4]+c[7]+c[8]>=2){
			int mn=c[3]+c[4]+2*(c[5]+c[6]+c[7])+3*c[8]+4*c[9],c1=c[3]+c[4]+c[8];
			int mx=c[1]+2*(c[2]+c[3]+c[6])+3*(c[4]+c[7])+4*(c[5]+c[8]+c[9]),c2=c[1]+c[4]+c[7];
			if(c1>=2)	mn+=c1%2;
			else	if(c1==1)	mn++;
			else	mn+=2;
			if(c2>=2)	mx-=c2%2;
			else	if(c2==1)	mx--;
			else	mx-=2;
			if(mn<=2*k&&2*k<=mx){
				cout<<"Yes"<<endl;
				continue;
			}
		}
		cout<<"No"<<endl;
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	freopen("in.in","r",stdin);
	freopen("out.out","w",stdout);
	Start=clock();
	Main();
	cerr<<double(clock()-Start)/CLOCKS_PER_SEC<<endl;
	return 0;
}
```
