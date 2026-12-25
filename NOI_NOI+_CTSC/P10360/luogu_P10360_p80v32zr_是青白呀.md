暴力枚举的总方案数是 $2^{35}$ 的，不能接受。考虑答案对 $2$ 取模意味着有很多最终效果一致的状态我们没必要每个都找出来，可以带着不确定的状态搜索。

具体地，我们一边遍历 $m$ 个命令，一边搜索并剪枝。对于第 $i$ 个命令，考虑如下三种情况：
1. 若 $a_i$、$b_i$ 的情况均已被确定，那么直接按照要求交换即可。
2. 若 $a_i$、$b_i$ 的情况有一个未被确定，则根据已被确定的那一个可以判定是否可能会交换。若判定可能交换，就执行交换操作，因为在可能交换的前提下，若两个实际情况不同，就满足交换条件；若两个的实际情况相同，此时交换和不交换是等价的。
3. 若 $a_i$、$b_i$ 的情况均未被确定。假设两者状态不同，则最终一定是 $a_i$ 位置的士兵准备好且 $b_i$ 位置的士兵未准备好，这里的两种方案对应的结果是一致的，贡献到答案里也会被模成 $0$，故不再考虑。否则两者状态相同，由于两个的状态需要同步，不好记录，我们直接枚举两种情况并继续往下搜索即可。

$m$ 条命令执行结束后，不难简单地在 $O(n^2)$ 的复杂度内枚举准备好的士兵区间来计算答案。你发现搜索过程中，每一次增加情况数都是在上述 3 的位置，并且每枚举一次就可以确定两个位置、同时情况数翻一番，故状态数不超过 $2^{17.5}$，可以搜出来。最终复杂度 $O(2^{\frac n2}(n^2+m))$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=1005,M=40,inf=2e9+7,mo=1e9+7;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m,a[N],b[N];
int st[M];
int ans[N];
void dfs(int x){
    if(x>m){
        int cntp=0;
        rep(i,1,n)
            cntp+=(st[i]==1);
        rep(i,1,n){
            int nwc=0;
            rep(j,i,n){
                if(st[j]==0)break;
                if(st[j]==1)nwc++;
                if(nwc==cntp)ans[j-i+1]^=1;
            }
        }
        return;
    }
    if(st[a[x]]>=0&&st[b[x]]>=0){
        bool swp=0;
        if(st[a[x]]==1&&st[b[x]]==0)swap(st[a[x]],st[b[x]]),swp=1;
        dfs(x+1);
        if(swp)swap(st[a[x]],st[b[x]]);
    }
    else if(st[a[x]]<0&&st[b[x]]<0){
        st[a[x]]=st[b[x]]=0,dfs(x+1);
        st[a[x]]=st[b[x]]=1,dfs(x+1);
        st[a[x]]=st[b[x]]=-1;
    }
    else{
        bool swp=0;
        if(st[a[x]]>=0){
            if(st[a[x]]==1)swp=1,swap(st[a[x]],st[b[x]]);
        }
        else{
            if(st[b[x]]==0)swp=1,swap(st[a[x]],st[b[x]]);
        }
        dfs(x+1);
        if(swp)swap(st[a[x]],st[b[x]]);
    }
}
int main(){
    read(n),read(m);
    rep(i,1,n)
        st[i]=-1;
    rep(i,1,m)
        read(a[i]),read(b[i]);
    dfs(1);
    rep(i,1,n)
        printf("%d ",ans[i]);
    return 0;
}
```
