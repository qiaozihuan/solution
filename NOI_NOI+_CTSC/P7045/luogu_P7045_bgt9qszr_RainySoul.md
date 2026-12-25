简单但是做法比较有趣的题。

考虑什么时候你构造不出来合法序列，就是无论如何排必定有相邻两个颜色一样的，这其实就是说某种颜色出现次数 $> \lceil \frac{n}{2}\rceil$，哎这不是绝对众数吗，扔一个[摩尔投票](https://oi-wiki.org/misc/main-element/#%E6%91%A9%E5%B0%94%E6%8A%95%E7%A5%A8%E7%AE%97%E6%B3%95)上去。首先一遍摩尔投票求绝对众数，但是你不知道到底有没有绝对众数所以你还需要 check 一遍，如果这就是绝对众数那么没有什么问题，但是如果这不是绝对众数你就炸缸了，现在 $2n-2$ 次操作已经被你用完了。

想到一个比较简单的做法，其实你可以在做摩尔投票的过程中直接将序列构造出来，考虑维护一个队列，里面元素颜色与当前 $ans$ 序列最末位置颜色一致，所以这个队列里面的元素需要后面处理。

1. `cnt=0` 直接将这个数从末尾加入 $ans$ 序列；
2. `cnt--` 就将这个数从末尾加入 $ans$ 序列，然后整一个队列里面的元素从末尾加入 $ans$ 序列；
3. `cnt++` 就将这个元素丢到队列里面。

如果最后队列里面仍有元素的话就无解。不过注意到这个做法只使用了 $n-1$ 次操作，所以它多半是错误的。

可以很轻松地 hack 掉这个做法的颜色序列：

```
1 2 3 3 3
```

我们可以修一修，这个做法是填完 `1 2 3` 之后队列里面还剩下 `3 3`，发现直接插空能放就放就是对的啦。这部分至多需要 $n-1$ 次操作，总操作次数恰好 $2n-2$。

哎我曹怎么写出来发现样例没过，气死我了。考虑 `1 2 2` 这样的情况，`cnt=0` 时不能直接将这个东西添加到 $ans$ 里面，还要判一下是不是和 $ans$ 序列末尾元素一样。

AC code：

```cpp
#include<bits/stdc++.h>
using namespace std;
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
int T,n,Q;
vector<int> ans,v;
int main(){
    T=read();
    while(T--){
        n=read(),Q=read();
        int now=0,cnt=1;
        v.clear(),ans.clear();
        ans.push_back(0);
        int temp=0;
        for(int i=1;i<n;i++){
            if(cnt==0){
                cout<<i<<" "<<temp<<endl;
                int ret=read();
                if(ret==1){
                    cnt=1;
                    now=i;
                    ans.push_back(i);
                    temp=i;
                }
                else{
                    cnt=1;
                    v.push_back(i);
                    now=i;
                }
                continue;
            }
            cout<<i<<" "<<now<<endl;
            int ret=read();
            if(!ret){
                v.push_back(i);
                cnt++;
            }
            else{
                ans.push_back(i);
                temp=i;
                if(!v.empty()){
                    ans.push_back(v.back());
                    temp=ans.back();
                    v.pop_back();
                }
                cnt--;
            }
        }
        int last=-1;
        for(int i=0;i<(int)ans.size();i++){
            if(v.empty())break;
            cout<<ans[i]<<" "<<v.back()<<endl;
            int ret=read();
            if(i==(int)ans.size()-1)last=ret;
            if(ret==0)i++;
            else{
                ans.insert(ans.begin()+i,v.back());
                v.pop_back();
                i++;
            }
        }
        if(v.size()==1){
            if(last==1){
                ans.insert(ans.end(),v.back());
                v.pop_back();
            }
        }
        if(!v.empty()){
            cout<<"-1"<<endl;
            continue;
        }
        cout<<n<<'\n';
        for(int i=0;i<(int)ans.size();i++)cout<<ans[i]<<" ";
        cout<<endl;
    }   
    return 0;
}
```
