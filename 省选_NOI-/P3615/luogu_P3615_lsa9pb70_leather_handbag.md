## 思路

首先考虑因为总共有 $2\times n$ 个人，需要耗时不超过 $n$，所以每时每刻两个厕所都要有人。

因为男生只能去混厕，女生则可以任意~~凭什么~~，那么一定得是男少女多，当某个时刻男生数量超过女生时，就会出现女厕空缺的情况，因为两个男生只有一个能去混厕，另外的只能等着，当后面没有女生的时候女厕就会空缺，就会超过时限。

所以只有在任何时刻男生人数都 $<$ 女生数量 $+2$ 时，才会合法，所以当出现这种情况时，我们就要把一些女生移到前面，而每次答案的贡献就是最后一个移动的女生。

考虑后缀和，把男的当成 $+1$，女的当成 $-1$，处理后缀和的最大值即可。

## 代码

```cpp
int n,m,k[N],cnt,ans,mx,num;
string s[N];
signed main(){
    read(n,m);
    rep(i,1,m) read(s[i],k[i]);
    dop(i,1,m){
        mx=num=0;
        dop(j,0,s[i].size()-1){
            if(s[i][j]=='F') num--;
            else num++;
            mx=max(mx,num);
        }
        ans=max({ans,cnt+mx,cnt+mx+(k[i]-1)*num});
        cnt+=k[i]*num;
    }
    if(cnt>0) cout<<-1;
    else if(ans>1) cout<<ans-1;
    else cout<<0; 
    return 0;
}
```
