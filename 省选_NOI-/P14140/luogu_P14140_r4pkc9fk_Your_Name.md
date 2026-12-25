### 题解
转化题意为询问区间有多少个位置满足：在区间内下标小于他且值比他小的位置的个数小于 $k$。

发现 $k$ 为定值，于是对每个位置找出如果有一个区间包含了这个位置，那么他能计入答案的最小左端点。考虑记 $pre_i$ 表示一个数前第 $k$ 个小于他的位置加一。也就是说在 $[pre_i,i]$ 中最多只有 $k-1$ 个数小于 $a_i$。这个东西可以把每个位置的数按从小到大的顺序加入，使用线段树二分找到我们要的 $pre_i$。

之后对于每个区间 $i$，会对所有包含了 $i$ 而左端点大于等于 $pre_i$ 的查询贡献 $1$。这个也可以把查询的左端点从小到大排序处理，并把每个 $i$ 按 $pre_i$ 从小到大加入即可。具体细节可以看代码。

### AC_Code
```cpp
/*

01010101  01010  10101     010101  01010101  0      1        1
1           1     0    0  1         1           1       0   0
01010101    0     10101     010101  01010101  0        1 1
1            1     01         1         1         1          0    
0              0     1 01     0         0         0         1
1          10101  0  0101 101010  1         1010101   0

*/

#include <iostream>
#include <cstring>
#include <cstdio>
#include <algorithm>
#define ls(x) x<<1
#define rs(x) x<<1|1
#define sum(x) tr[x].sum
#define int long long

using namespace std;

const int N=1e6+10;

int n,k,q,pre[N],ans[N];

struct monster{
    int val,id;
    bool operator < (const monster &b) const{
        return val<b.val;
    }
};
monster a[N];

struct node{
    int sum;
};
node tr[N<<2];

inline void pushup(int p){
    sum(p)=sum(ls(p))+sum(rs(p));
}

inline void build(int p,int pl,int pr){
    sum(p)=0;
    if(pl==pr){
        return;
    }
    int mid=pl+pr>>1;
    build(ls(p),pl,mid);
    build(rs(p),mid+1,pr);
}

inline void modify(int p,int pl,int pr,int pos,int val){
    sum(p)+=val;
    if(pl==pr){
        return;
    }
    int mid=pl+pr>>1;
    if(pos<=mid){
        modify(ls(p),pl,mid,pos,val);
    }
    if(pos>mid){
        modify(rs(p),mid+1,pr,pos,val);
    }
}

inline int query(int p,int pl,int pr,int l,int r){
    if(l>r){
        return 0;
    }
    if(l<=pl&&r>=pr){
        return sum(p);
    }
    int res=0;
    int mid=pl+pr>>1;
    if(l<=mid){
        res+=query(ls(p),pl,mid,l,r);
    }
    if(r>mid){
        res+=query(rs(p),mid+1,pr,l,r);
    }
    return res;
}

inline int find(int p,int pl,int pr,int k){
    if(pl==pr){
        return pl;
    }
    int temp=sum(ls(p)),mid=pl+pr>>1;
    if(temp>=k){
        return find(ls(p),pl,mid,k);
    }
    return find(rs(p),mid+1,pr,k-temp);
}

inline bool cmp(monster a,monster b){
    return a.val>b.val;
}

struct question{
    int l,r,id;
    bool operator < (const question &b) const{
        return l<b.l;
    }
};
question que[N];

// #define getchar getchar_unlocked

inline int rd(){
    int x=0;
    char c=0;
	while(!isdigit(c)){
        c=getchar();
    }
	while(isdigit(c)){
        x=10*x+c-'0';
        c=getchar();
    }
	return x;
}
inline void wrt(int x){
    if(x>9){
        wrt(x/10);
    }
    putchar('0'+x%10);
}
signed main(){
    n=rd();
    k=rd();
    q=rd();
    for(int i(1);i<=n;++i){
        a[i].val=rd();
        a[i].id=i;
    }
    sort(a+1,a+n+1);//保证前面加的全是小于他的。
    for(int i(1);i<=n;++i){
        modify(1,1,n,a[i].id,1);
        int temp=query(1,1,n,1,a[i].id);//前面一共有多少个数
        if(temp<=k){
            pre[a[i].id]=1;
        }
        else{
            temp-=k;//转成查前缀
            pre[a[i].id]=find(1,1,n,temp)+1;
        }
    }
    for(int i(1);i<=n;++i){
        a[i].val=pre[i];
        a[i].id=i;
    }
    sort(a+1,a+n+1);
    for(int i(1);i<=q;++i){
        que[i].l=rd();
        que[i].r=rd();
        que[i].id=i;
    }
    sort(que+1,que+q+1);
    build(1,1,n);
    for(int i(1),j(1);i<=q;++i){
        while(j<=n&&a[j].val<=que[i].l){
            modify(1,1,n,a[j].id,1);
            j++;
        }//把所有pre_i<=当前查询的左端点的位置加入
        ans[que[i].id]=query(1,1,n,que[i].l,que[i].r);//直接查有几个
    }
    for(int i(1);i<=q;++i){
        wrt(ans[i]);
        putchar('\n');
    }
    return 0;
}
```
提一嘴，赛时没加快读被卡常了，这两遍线段树的常数确实有点大了。

_完结撒花。_
