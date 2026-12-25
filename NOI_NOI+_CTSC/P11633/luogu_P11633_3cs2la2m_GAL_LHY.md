### 注意事项

~~本片题解可能需要卡常才能通过！！！~~

[原题传送门](https://www.luogu.com.cn/problem/P11633)、[双倍经验](https://www.luogu.com.cn/problem/P11630)。

# 思路

一道动态开点 ~~（这就是为什么常数大的原因）~~ 线段树优化 dp 模板题。我们容易想到暴力 dp 的做法：记 $dp_{i,j}$ 为前 $i$ 名士兵，其中第 $i$ 名士兵进攻了 $j$ 次的收益总和减去代价总和的最大值。显然完成转移后，答案为 $\max_{i=0}^{S}dp_{n,i}$（$S$ 为最大的攻击次数）。考虑转移：我们转移下样例发现我们只需要更新 $dp_{i,a_i}$ 与 $dp_{i,a_{i-1}}$ 即可（原因：两种状态分别是士兵贡献于不贡献的特殊节点，其余的可以由该节点转移得到贡献）；显而易见，第一维可以滚掉，故方程为：

$$
dp_{a_{i-1}}=\max_{j=a_i}^{S} dp_{j}
$$

、

$$
\begin{aligned}
dp_{a_{i}}&=\max_{j=0}^{a_{i-1}} [dp_{j}-m\times(a_i-j)]\\
&=\max_{j=0}^{a_{i-1}} (dp_{j}-m\times a_i+m\times j)\\
&=(\max_{j=0}^{a_{i-1}} dp_{j}+m\times j)-m\times a_i
\end{aligned}
$$

（此处第一个方程的意义为：比上次进攻的次数要少时，所以可以不拓宽区间；第二个方程的意义为：比上次进攻的次数要多时，所以可以减少进攻次数的花销），最后要记得加上杀死士兵的贡献即可。我们维护两棵线段树，分别维护 $dp_j$，$dp_{j}+m\times j$ 的区间最大值，即可实现 $O(\log S)$ 转移。总复杂度为：$O(\sum n\log S)$。可以[通过](https://www.luogu.com.cn/record/279590132)。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
void read(int &x) {
	x=0;
	char y=getchar();
	bool flag=0;
	while(y<'0' || y>'9') {
		if(y=='-')flag=1;
		y=getchar();
	}
	while((y>='0' && y<='9')) {
		x=(x<<1)+(x<<3)+(y-'0');
		y=getchar();
	}
	if(flag)x=-x;
}
void write(long long x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x<10)putchar(x+'0');
	else {
		write(x/10);
		putchar(x%10+'0');
	}
}
int r1,r2;
const int N=5e5+5;
struct Seg_Tree_1{
    long long lb[N*20],sum[N*20];
    int ch[2][N*20],tot;
    void New(int &d){
        if(!d){
            d=++tot;
            sum[d]=-1e18;
            lb[d]=ch[1][d]=ch[0][d]=0;
        }
    }
    void Up(int d){
        sum[d]=max(sum[ch[0][d]],sum[ch[1][d]]);
    }
    void Down(int d){
        if(lb[d]){
            New(ch[0][d]);New(ch[1][d]);
            sum[ch[0][d]]+=lb[d];
            sum[ch[1][d]]+=lb[d];
            lb[ch[0][d]]+=lb[d];
            lb[ch[1][d]]+=lb[d];
            lb[d]=0;
        }
    }
    void build(int d){
        sum[d]=-1e18;
        lb[d]=ch[1][d]=ch[0][d]=0;
        tot=1;
    }
    void change(int &d,int l,int r,int x,int y,long long  k){
        New(d);
        if(x<=l && r<=y){
            sum[d]+=k;
            lb[d]+=k;
            return ;
        }
        int mid=(l+r)>>1;
        Down(d);
        if(mid>=x)change(ch[0][d],l,mid,x,y,k);
        if(mid<y)change(ch[1][d],mid+1,r,x,y,k);
        Up(d);
    }//区间加
    void Max(int &d,int l,int r,int k,long long  x){
        New(d);
        if(l==r){
            sum[d]=max(x,sum[d]);
            return ;
        }
        int mid=(l+r)>>1;
        Down(d);
        if(mid>=k)Max(ch[0][d],l,mid,k,x);
        else Max(ch[1][d],mid+1,r,k,x);
        Up(d);
    }//赋值 tips:可以选择不换！
    long long  query(int d,int l,int r,int x,int y){
        if(y<l || r<x)return -1e18;
        New(d);
        if(x<=l && r<=y)return sum[d];
        Down(d);
        int mid=(l+r)>>1;
        return max(query(ch[0][d],l,mid,x,y),query(ch[1][d],mid+1,r,x,y));
    }
}f2,f1;//线段树 tips:注意卡常！！！
int n,m,a[N],b[N];
long long a1,a2,a3;
void work(){
    r1=r2=0;
    read(n);read(m);
    f1.build(r1);
    f2.build(r2);
    f2.Max(r2,0,1e9,0,0);
    f1.Max(r1,0,1e9,0,0);
    for(int i=1;i<=n;i++){
        read(a[i]);read(b[i]);
        a2=f2.query(r2,0,1e9,a[i],1e9);
        a1=f1.query(r1,0,1e9,0,a[i]-1);
        f2.Max(r2,0,1e9,a[i]-1,a2);
        f1.Max(r1,0,1e9,a[i]-1,a2+1LL*m*(a[i]-1));//转移方程 1
        f2.Max(r2,0,1e9,a[i],a1-1LL*m*a[i]);
        f1.Max(r1,0,1e9,a[i],a1);//转移方程 2
        f1.change(r1,0,1e9,a[i],1e9,b[i]);
        f2.change(r2,0,1e9,a[i],1e9,b[i]);//增加贡献
    }
    write(f2.query(r2,0,1e9, 0, 1e9));
    putchar('\n');
}
signed main() {
    int T;
    read(T);
    while(T--)work();//tips:多测清空！！！
	return 0;
}
```

完结撒花！！
