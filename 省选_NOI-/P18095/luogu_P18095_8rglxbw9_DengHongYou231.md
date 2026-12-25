构造题竟然写了 $122$ 行！


首先这个排列的限制就是个滚木，直接令它是 $1,2,3, \cdots$。

那么题意可以翻译为，从 $1$ 开始在 $n$ 个点的树上走，从 $1$ 走到 $2$，从 $2$ 走到 $3$，$\cdots$，共 $n-1$ 步，所停留的顶点互不相同。

其次发现，有一个完整的小图后在往上加边是简单的。

对于 $a_1$，直接往外长一条边。

对于 $a_2$，就挑一个点长个菊花。

对于 $a_3$，考虑一条边的两个端点分别长出两个菊花，在两部来回跑。

所以直接构造一个合法的小图即可。

分讨，以下为每种情况对应的图。

对应代码中的顺序：

1. $a_1=0 \land a_3=0$

此情况无解。

证明：

![](https://cdn.luogu.com.cn/upload/image_hosting/zasqttwu.webp)

从 $1$ 走到 $2$ 后，考虑当前点与 $rt$ 的距离，这显然必为奇数，永远走不到，矛盾。

2. $a_1=0 \land a_2 \ge 2$

![](https://cdn.luogu.com.cn/upload/image_hosting/vt6aqpro.webp)

3. $a_1=0 \land a_2=1$

![](https://cdn.luogu.com.cn/upload/image_hosting/42aonqa0.webp)


4. $a_1=0 \land a_2=0$

![](https://cdn.luogu.com.cn/upload/image_hosting/bdvznor6.webp)

5. $a_1 \ge 1 \land a_2=0 \land a_3=0$

![](https://cdn.luogu.com.cn/upload/image_hosting/znsqpvvd.webp)

6. $a_1 \ge 2 \land a_2=0$

![](https://cdn.luogu.com.cn/upload/image_hosting/1if8jt9p.webp)

7. $a_1=1 \land a_2=0$

![](https://cdn.luogu.com.cn/upload/image_hosting/rbdnxy47.webp)

8. $a_1 \ge 1 \land a_2 \ge 1$

![](https://cdn.luogu.com.cn/upload/image_hosting/znsqpvvd.webp)

::::success[完整代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
int T,n,a,b,c,now;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin>>T;
    while(T--){
        cin>>n>>a>>b>>c;
        if(!a){
            if(!c){
                cout<<"-1\n";
                continue;
            }if(b>=2){
                cout<<"1 3\n";
                cout<<"1 4\n";
                cout<<"4 2\n";
                b-=2;
                --c;
                if(b){
                    for(int i=0;i<b;++i)cout<<"1 "<<i+5<<'\n';
                    now=b+4;
                    int t=0;
                    for(int i=0;i<c;++i){
                        if(!t)cout<<"4 "<<++now<<'\n';
                        else cout<<"1 "<<++now<<'\n';
                        t^=1;
                    }
                }else{
                    int t=0;
                    now=4;
                    for(int i=0;i<c;++i){
                        if(!t)cout<<"3 "<<++now<<'\n';
                        else cout<<"1 "<<++now<<'\n';
                        t^=1;
                    }
                }
            }else if(b==1){
                cout<<"4 1\n";
                cout<<"6 1\n";
                cout<<"1 7\n";
                cout<<"7 3\n";
                cout<<"7 5\n";
                cout<<"5 2\n";
                --b;
                c-=5;
                int t=0;
                now=7;
                for(int i=0;i<c;++i){
                    if(!t)cout<<"4 "<<++now<<'\n';
                    else cout<<"1 "<<++now<<'\n';
                    t^=1;
                }
            }else{
                cout<<"4 7\n";
                cout<<"4 1\n";
                cout<<"1 6\n";
                cout<<"1 8\n";
                cout<<"8 3\n";
                cout<<"8 5\n";
                cout<<"5 2\n";
                c-=7;
                int t=0;
                now=8;
                for(int i=0;i<c;++i){
                    if(!t)cout<<"4 "<<++now<<'\n';
                    else cout<<"1 "<<++now<<'\n';
                    t^=1;
                }
            }
        }else{
            if(!b){
                if(!c)for(int i=1;i<n;++i)cout<<i<<' '<<i+1<<'\n',a=0;
                else if(a>=2){
                    cout<<"3 4\n";
                    cout<<"4 1\n";
                    cout<<"1 2\n";
                    now=4;
                    a-=2;
                    --c;
                    int t=0;
                    for(int i=0;i<c;++i){
                        if(!t)cout<<"2 "<<++now<<'\n';
                        else cout<<"1 "<<++now<<'\n';
                        t^=1;
                    }
                }else{
                    --a;
                    c-=4;
                    cout<<"4 1\n";
                    cout<<"1 6\n";
                    cout<<"6 3\n";
                    cout<<"6 5\n";
                    cout<<"5 2\n";
                    now=6;
                    int t=0;
                    for(int i=0;i<c;++i){
                        if(!t)cout<<"4 "<<++now<<'\n';
                        else cout<<"1 "<<++now<<'\n';
                        t^=1;
                    }
                }
            }else{
                --a;
                cout<<"1 2\n";
                for(int i=0;i<b;++i)cout<<"1 "<<i+3<<'\n';
                now=b+2;
                int t=0;
                for(int i=0;i<c;++i){
                    if(!t)cout<<"2 "<<++now<<'\n';
                    else cout<<"1 "<<++now<<'\n';
                    t^=1;
                }
            }
        }while(a--){
            cout<<now<<' '<<now+1<<'\n';
            ++now;
        }for(int i=1;i<=n;++i)cout<<i<<' ';
        cout<<'\n';
    }return 0;
}
```
::::

![](https://cdn.luogu.com.cn/upload/image_hosting/dufec57a.webp)
