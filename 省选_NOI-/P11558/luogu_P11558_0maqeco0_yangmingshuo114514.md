我们转化一下和谐序列的限制，把它变成 $a_{i+2}=a_{i+1}-a_i(1\le i\le n-2)$，所以现在只需要确定前两个数 $a_1,a_2$ 就可以知道整个序列。

考虑用模拟退火随机前两个数计算距离。但是知道前两个数直接根据递推式计算距离是 $O(n)$ 的，我们需要优化它的复杂度。

我们找一下规律，发现：$a_3=-a_1+a_2,a_4=-a_1,a_5=-a_2,a_6=a_1-a_2,a_7=a_1,a_8=a_2,\cdots$，从 $a_7$ 开始出现了同样的周期。通过找规律，我们得到 $a_{i+6}=a_i$。所以我们直接把 $b_i$ 按 $i$ 模 $6$ 的余数分类，问题就转化为了已知一个数和一个序列，求这个数和这个序列里的每个数的差的绝对值之和。这个用二分 + 前缀后缀和是很好实现的。这样做的话，计算距离的时间复杂度就降到了 $O(\log n)$。

还有一个优化，就是注意到 $a_{i+3}=-a_i$，所以我们把 $i$ 模 $6$ 余 $4,5,0$ 的 $b_i$ 取反后分别归入 $i$ 模 $1,2,3$ 就可以了。这样常数是会少一半的。

code:
```cpp
#include<bits/stdc++.h>
#define il inline
#define ll long long
const double low=0.9997;
const double sttem=1000;
const double eps=1e-9;
const int M=300005;
using namespace std;
mt19937 RAND(time(0));
int n,f;ll b[M];
ll res;char ch;
double tem;
il ll read(){
    res=0,ch=getchar(),f=1;
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        res=(res<<3)+(res<<1)+(ch&15);
        ch=getchar();
    }
    return f==1?res:-res;
}
void printt(ll x){
    if(x==0) return;
    printt(x/10);
    putchar(x%10+'0');
}
void print(ll x){
    if(x<0) putchar('-'),x=-x;
    if(x==0){
        putchar('0');
        putchar('\n');
        return;
    }
    printt(x);
    putchar('\n');
}
int tot[3];ll a[3][M];
ll suf[3][M],pre[3][M];
int p1,p2,p3;
il ll calc(ll x,ll y){
    p1=lower_bound(a[0]+1,a[0]+tot[0]+1,x)-a[0];
    p2=lower_bound(a[1]+1,a[1]+tot[1]+1,y)-a[1];
    p3=lower_bound(a[2]+1,a[2]+tot[2]+1,-x+y)-a[2];
    res=(p1+p1-2-tot[0])*x+suf[0][p1]-pre[0][p1-1];
    res+=(p2+p2-2-tot[1])*y+suf[1][p2]-pre[1][p2-1];
    res+=(p3+p3-2-tot[2])*(-x+y)+suf[2][p3]-pre[2][p3-1];
    return res;
}
ll intrand(){
    return RAND()-2147483648ll;
}
ll ansx,ansy,anse;
ll nowx,nowy,nowe,de;
void SA(){
    tem=sttem;
    while(tem>eps){
        nowx=ansx+intrand()*tem;
        nowy=ansy+intrand()*tem;
        nowe=calc(nowx,nowy);
        de=nowe-anse;
        if(de<0)
			ansx=nowx,ansy=nowy,anse=nowe;
        else if(exp(-de/tem)*INT_MAX>RAND())
            ansx=nowx,ansy=nowy;
        tem*=low;
    }
}
int main(){
    n=read();
    for(int i=1;i<=n;i++)
        b[i]=read();
    for(int i=1;i<=n;i++){
    	if(i%6==1) a[0][++tot[0]]=b[i];
    	if(i%6==2) a[1][++tot[1]]=b[i];
    	if(i%6==3) a[2][++tot[2]]=b[i];
    	if(i%6==4) a[0][++tot[0]]=-b[i];
    	if(i%6==5) a[1][++tot[1]]=-b[i];
    	if(i%6==0) a[2][++tot[2]]=-b[i];
	}
	sort(a[0]+1,a[0]+tot[0]+1);
	sort(a[1]+1,a[1]+tot[1]+1);
	sort(a[2]+1,a[2]+tot[2]+1);
	for(int i=0;i<3;i++){
		for(int j=1;j<=tot[i];j++)
			pre[i][j]=pre[i][j-1]+a[i][j];
		for(int j=tot[i];j;j--)
			suf[i][j]=suf[i][j+1]+a[i][j];
	}
    ansx=b[1];ansy=b[2];
    anse=calc(ansx,ansy);
    for(int i=1;i<=50;i++) SA();
    print(anse);
    return 0;
}
