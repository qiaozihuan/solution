第一道 Ynoi 纪念一下。

## 思路

区间查询，无修改，$n\le 5\times 10^5$ 而且关键是**时限有足足 $3$ 秒**。

果断考虑莫队。

我们每一次新加入一个元素产生的贡献为：

$$ \sum_{i=1}^{r} [a_i=a_r](\sum_{j=1}^{r}[a_j<a_r]-\sum_{j=1}^{i}[a_j<a_i])$$

只需要将上述式子拆开使用树状数组统计即可。

删除元素时同理。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int read(){
   int s=0,w=1;
   char ch=getchar();
   while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
   while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=getchar();
   return s*w;
}
inline void out(int x){ 
    if(x==0){putchar('0');return;}
	int len=0,k1=x,c[10005];
	if(k1<0)k1=-k1,putchar('-');
	while(k1)c[len++]=k1%10+'0',k1/=10;
	while(len--)putchar(c[len]);
}
const int N=1e6+5;
struct node{
    int L,R,k;
}q[N];
int n,m;
int pos[N],ans[N],cnt[N],a[N],ll[N],rr[N],tre[N];
bool cmp(node a,node b){
    if(pos[a.L]!=pos[b.L])return pos[a.L]<pos[b.L];
    if(pos[a.L]&1)return a.R>b.R;
    return a.R<b.R;
}
int ANS=0;
inline void add(int x){
    ANS+=abs(cnt[x]*rr[a[x]]-ll[a[x]]);
    ll[a[x]]+=cnt[x],rr[a[x]]++;
}
inline void del(int x){
    ll[a[x]]-=cnt[x],rr[a[x]]--;
    ANS-=abs(cnt[x]*rr[a[x]]-ll[a[x]]);
}
inline int l_bit(int x){
	return x&(-x);
}
inline int ask(int x){
	int z=0;
	while(x){
		z+=tre[x];
		x-=l_bit(x);
	}
	return z;
}
inline void upd(int x){
	while(x<=n){
		tre[x]++;
		x+=l_bit(x);
	}
}
signed main(){
    n=read(),m=read();
    int block=sqrt(n);
    for(int i=1;i<=n;i++){
        a[i]=read();
        pos[i]=(i-1)/block+1;
    }
    for(int i=1;i<=m;i++){
        q[i].L=read(),q[i].R=read();
        q[i].k=i;
    }
    sort(q+1,q+m+1,cmp);
    for(int i=1;i<=n;i++)cnt[i]=ask(a[i]-1),upd(a[i]);
    int L=1,R=0;
    for(int i=1;i<=m;i++){
        while(L<q[i].L)del(L++);
        while(R>q[i].R)del(R--);
        while(L>q[i].L)add(--L);
        while(R<q[i].R)add(++R);
        ans[q[i].k]=ANS;
    }
    for(int i=1;i<=m;i++)out(ans[i]),puts("");
    return 0;
}
```

时间复杂度 $O(n\sqrt{n})$。
