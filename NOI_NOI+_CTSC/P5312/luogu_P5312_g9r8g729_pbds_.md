不是，这题还能交题解？？

首先考虑没有排序操作和全局异或咋做。容易发现这就是个前缀和，直接做就行了。

然后考虑加上全局异或咋做。我们可以对于每一位都维护前缀和，然后异或打全局标记，查询的时候看看每一位有没有被打标记即可。

然后考虑加上排序操作咋做。

首先考虑如果始终有序（即每次插入都进行一次排序操作）且没有异或操作咋做。~~注意到这是 Ynoi，所以一定要用数据结构。~~ 相当于查询全局 $[l,r]$ 小值的和，动态开点权值线段树上二分即可。

再考虑不始终有序（排序操作独立）咋做。容易发现序列一定是一段有序的前缀加上无序的后缀，我们对于有序的前缀用数据结构，无序的后缀用前缀和，排序就是把整个后缀加到前缀的数据结构里面，由于每个元素只会加一次，所以复杂度是对的。

最后考虑再次加上异或操作。支持维护异或的数据结构当然是 01-Trie 了，我们可以把 01-Trie 当成动态开点权值线段树，在上面查询即可。打两个全局标记，分别表示上次排序操作前的所有异或操作的异或和，和上次排序操作后的所有异或操作的异或和，第一个标记表示 Trie 树查询时每一位是否需要交换左右儿子，第二个标记表示查询时需要异或上的数。由于第二个标记的存在，Trie 树的每个节点都还得独立维护子树中每一位为 $1$ 的数量。排序操作就把无序后缀往 Trie 树里加即可。时间复杂度 $O(n\log^2 V)$，空间复杂度 $O(n\log^2 V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int ttag=0,ptag=0;
struct node{
    int cnt;
    int b[31];
    int son[2];
}tr[2000005];
int cnt=1;
void ins(int x){
    int now=1;
    tr[now].cnt++;
    for(int j=30;j>=0;j--)tr[now].b[j]+=x>>j&1;
    for(int i=30;i>=0;i--){
        if(!tr[now].son[x>>i&1])tr[now].son[x>>i&1]=++cnt;
        now=tr[now].son[x>>i&1];
        tr[now].cnt++;
        for(int j=30;j>=0;j--)tr[now].b[j]+=x>>j&1;
    }
}
long long qry(int k,int l,int r,int p,int now){
    if(p==-1){
        return 1ll*(r-l+1)*(ttag^ptag^now);
    }
    if(l==1&&r==tr[k].cnt){
        long long ans=0;
        for(int j=0;j<=30;j++)ans+=(1ll*(((ttag^ptag)>>j&1)?tr[k].cnt-tr[k].b[j]:tr[k].b[j]))<<j;
        return ans;
    }
    int s0=tr[k].son[0],s1=tr[k].son[1];
    if(ttag>>p&1)swap(s0,s1);
    int cnt=tr[s0].cnt;
    long long ans=0;
    if(l<=cnt)ans+=qry(s0,l,min(r,cnt),p-1,(ttag>>p&1)?now|(1<<p):now);
    if(r>cnt)ans+=qry(s1,max(l-cnt,1),r-cnt,p-1,(ttag>>p&1)?now:now|(1<<p));
    return ans;
}
int a[200005],pres[200005][31];
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        for(int j=0;j<=30;j++)pres[i][j]=pres[i-1][j]+(a[i]>>j&1);
    }
    int lb=1;
    int q;
    cin>>q;
    while(q--){
        int op;
        cin>>op;
        if(op==1){
            int x;
            cin>>x;
            x^=ttag^ptag;
            a[++n]=x;
            for(int j=0;j<=30;j++)pres[n][j]=pres[n-1][j]+(a[n]>>j&1);
        }
        if(op==2){
            int l,r;
            cin>>l>>r;
            long long ans=0;
            if(l<lb)ans+=qry(1,l,min(r,lb-1),30,0);
            if(r>=lb){
                int z=max(lb,l);
                for(int j=0;j<=30;j++)ans+=(1ll*(((ttag^ptag)>>j&1)?(r-z+1)-(pres[r][j]-pres[z-1][j]):pres[r][j]-pres[z-1][j]))<<j;
            }
            cout<<ans<<'\n';
        }
        if(op==3){
            int x;
            cin>>x;
            ptag^=x;
        }
        if(op==4){
            ttag^=ptag;
            ptag=0;
            for(int i=lb;i<=n;i++)ins(a[i]);
            lb=n+1;
        }
    }
}
```
