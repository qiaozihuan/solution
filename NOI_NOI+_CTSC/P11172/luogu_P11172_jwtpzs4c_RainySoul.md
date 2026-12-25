我这里有一个比较不牛的构造。

首先考虑填 $01234\dots (n-1)$ 这样一共 $n$ 个数，这一段答案是 $\frac{(1+n)\times n}{2}$，然后考虑将一段后缀全部减一会使答案减小 $\lceil$ 后缀长度 $\rfloor$，于是我们可以贪心地调整，能减则减。这里可以构造出 $\frac{3000\times (3000+1)}{2}=4501500$ 的。

看到数据范围有个 $4\times 10^6 \to 8\times 10^6$，启示我们能否考虑加倍，然后在最前面填一个 $\text{inf}$ 就可以实现 $k \to 2k$ 的加倍，填 $0$ 可以实现 $k \to 2k+1$。于是拿到了 $45$ 分。

感觉这个做法还比较有前途，考虑前面填一堆 $0$ 后面填 $01234\dots (y-1)$ 然后调整。设填了 $x$ 个 $0$，则此时最大可以构造出 $\frac{x(x+1)}{2}+x\frac{y(y+1)}{2}$，并且有 $y=n-x$。大约在 $x=\frac{1}{3}n$ 时取到最大值，堪堪能过 $2\times 10^9$。

但是因为我们填的是 $x(\frac{x+1}{2}+num)$（$num$ 是后面调整之后的值），这样显然填不出一些大质数，考虑在前面全 $0$ 段塞一点 $\text{inf}$，发现填 $\text{inf}$ 使 $x\times num$ 部分是不变的，而在前面 $x$ 个 $0$ 中间插入连续的 $k$ 个 $\text{inf}$ 会使得答案减小 $\frac{k(k+1)}{2}$。

于是现在是 $c=1001 \times num+\frac{1000\times(1000+1)}{2}-res$，其中 $res$ 部分就是在前面全 $0$ 段里若干次插入连续的 $\text{inf}$ 带来的贡献。直接令 $num=\frac{c-\frac{1000\times 1001}{2}}{1001}+1$ 可以保证 $res < 1000$，仍然贪心地调整，如果可以减 $\frac{k\times (k+1)}{2}$ 就减。

不过比较不牛的地方是你需要判掉 $c < 500500$ 的部分不然 $num$ 算出来是错的。

```cpp
#include<bits/stdc++.h>
#define int long long
#define inf (int)2e9
using namespace std;
const int N=3010;
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}
int ans[N],ans1[N];
signed main(){
    int T=read();
    while(T--){
        int c=read(); 
        if(c<=3000){
            if(c==0){
                cout<<1<<'\n';
                cout<<1<<'\n';
                continue;
            }
            cout<<c<<"\n";
            cout<<0<<" ";
            for(int i=2;i<=c;i++)cout<<inf<<" ";
            cout<<"\n";
            continue;
        }
        else if(3000<c&&c<=500500){
            int t=3000;
            cout<<t<<'\n';
            for(int i=1;i<=t;i++)ans[i]=i-1;
            int sum=(1+t)*t/2;
            for(int i=2;i<=t;i++){
                if(sum-(t-i+1)>=c){
                    sum-=t-i+1;
                    for(int j=i;j<=t;j++){
                        ans[j]--;
                        if(ans[j]==0)ans[j]=inf;
                    }
                }
            }
            for(int i=1;i<=t;i++)cout<<ans[i]<<" ";
            cout<<'\n';
            continue;
        }
        c-=1000*1001/2;
        int num=c/1001+1,res=1001*num-c,lenz=2000,leny=1000;
        if(num<=2000){
            lenz=num;
            ans[1]=0;
            for(int i=2;i<=lenz;i++)ans[i]=inf;
        }
        else{
            for(int i=1;i<=lenz;i++)ans[i]=i-1;
            int sum=(1+lenz)*lenz/2;
            for(int i=2;i<=lenz;i++){
                if(sum-(lenz-i+1)>=num){
                    sum-=lenz-i+1;
                    for(int j=i;j<=lenz;j++){
                        ans[j]--;
                        if(ans[j]==0)ans[j]=inf;
                    }
                }
            }
        }
        for(int i=1;i<=leny;i++)ans1[i]=0;
        for(int i=1;i<leny;i++){
            for(int j=leny-i;j>0;j--){
                if(res>=j*(j+1)/2){
                    res-=j*(j+1)/2;
                    for(int k=i;k<=i+j-1;k++)ans1[k]=inf;
                    i+=j;
                    break;
                } 
                
            }
        }
        cout<<leny+lenz<<'\n';
        for(int i=1;i<=leny;i++)cout<<ans1[i]<<" ";
        for(int i=1;i<=lenz;i++)cout<<ans[i]<<" ";
        cout<<'\n';
    }
    return 0;
}
```

稳稳拿下最劣解。
