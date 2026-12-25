场上看到串串题就应激了啊，酷酷酷做了一阵发现常规做法完全无法处理吐了啊。

到了后半程再次来做这个串串啊，常规手段不行那就要试试小巧思了。

然后就想起来一个 border 转回文的经典套路啊，把原串翻转之后间隔插回原串。

于是很快啊，直接把串串按照询问中心翻转然后再插回去看看会发生什么。

然后就发现答案就是回文串个数啊，但是回文串要满足以下条件：

- 长度为偶数。

- 从奇数位开始。

然后上个马拉车啪的一下就做完了啊，时间复杂度 $O(nq)$。

```cpp
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
const int maxn=5000010;
char a[maxn];
char c[maxn];
int f[maxn];
ll calc(int n){
    // printf("calc : ");
    // for(int i=1;i<=n;i++) printf("%c",a[i]);
    // printf("\n");
    for(int i=1;i<=n;i++) f[i]=0;
    int r=-1,j,p;
    for(int i=1;i<=n;i++){
        if(i<=r) f[i]=min(f[p*2-i],r-i);
        while(i-f[i]>0&&i+f[i]<=n&&a[i+f[i]]==a[i-f[i]]) f[i]++;
        f[i]--;
        if(i+f[i]>r) r=i+f[i],p=i;
    }   
    // for(int i=1;i<=n;i++)
    //     printf("%d ",f[i]);
    // printf("\n");
    ll sum=0;
    for(int i=1;i<=n/2;i++){
        if(a[i]!='#'||!f[i]) continue;
        sum+=f[i]/4;
        if(f[i]%4>=1&&(i-1)%4==1) sum++;
        if(f[i]%4>=3&&(i-3)%4==1) sum++;
    }return sum;
}
int n,m,q;
int main(){
    scanf("%d%d",&n,&q);
    scanf("%s",c+1);
    while(q--){
        int k; scanf("%d",&k),m=0;
        int l=max(1,k-n),r=min(n,k-1);
        int p1=l,p2=r;
        while(p1<=r&&p2>=l){
            a[++m]=c[p1],a[++m]='#';
            a[++m]=c[p2],a[++m]='#';
            p1++,p2--;
        }
        printf("%lld\n",calc(m));
    }
    return 0;
}
```
