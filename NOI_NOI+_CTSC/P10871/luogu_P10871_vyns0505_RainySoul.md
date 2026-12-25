非常有趣，一般有趣的构造题我就认为它是个好题。推荐不要观看题解自己玩一会。

首先看到这个题容易想到如果最外层已经是一个圈了那么最外层会给里面的任何一个点在八个方向上各提供一个贡献，所以外部的点直接不需要考虑了，相当于你从 $n\times n$ 的递归到了一个 $(n-2) \times (n-2)$ 的小问题。

然后考虑能否填出外围一圈。发现填到还剩三个角的时候有点填不动了。

```
0110
1001
1001
1110
```

此时尝试动一个里面的点。这个时候你只需要考虑里面小矩阵的四个角就可以了，不然对于现在空出来的大矩阵的三个角没有任何贡献。然后手模一下这四种情况，发现有成立的：

```
0110 --> 0110 --> 0110 --> 0111 --> 1111
1001 --> 1001 --> 1001 --> 1001 --> 1001
1001 --> 1011 --> 1011 --> 1011 --> 1011
1110 --> 1110 --> 1111 --> 1111 --> 1111
```

而动小矩阵的一角这完全没有问题，相当于你每次构造外面一个圈的时候从这个圈的一角开始构造，这是能够做到的。我们有从左下角开始，先将右边下边填完，再填左边上边的神秘构造。

拿 $4\times 4$ 的举例，开始两步你将矩阵填成这个样子：

```
0000-->0000
0000-->0000
0000-->0001
1000-->1000
```

然后你最后一行从右到左，最后一列从下往上两个两个交替着填就可以了。like this：

```
0000-->0000-->0000-->0000
0000-->0000-->0000-->0001
0001-->0001-->0001-->0001
1000-->1010-->1110-->1110
```

这样做为什么是对的？当一个格子对角线上有点的时候当前行或列中只有奇数个点，而当对角线上没有点的时候当前行或列中恰有偶数个点。第一列与第一行也是相同的办法，由于你已经将最后一行与最后一列填好了，而这两个部分一定会给第一行任意点提供恰好 $2$ 的贡献，给第一列任意点提供恰好 $3$ 的贡献。然后简单了。

```
0000-->0100-->0100-->0100-->0110
0001-->0001-->1001-->1001-->1001
0001-->0001-->0001-->1001-->1001
1110-->1110-->1110-->1110-->1110
```

然后就是 $n$ 往 $n-2$ 递归了。奇数时显然递归到 $n\le 3$ 之后可以直接填满不可能有更优的了。

```
000-->000-->000-->000-->000-->000-->100-->110-->111-->111
000-->000-->001-->101-->101-->111-->111-->111-->111-->111
000-->100-->100-->100-->101-->101-->101-->101-->101-->111
```

但是你发现一个诡异的事情：按照这个做法从 $4\times 4$ 递归到 $2\times 2$ 之后，$2\times 2$ 中明显会空出来 $3$ 个格子，手玩时却发现 $4\times 4$ 可以填到只空 $2$ 个格子，难道我们打假算了？但是它看起来真的很对啊。其实这个好办，反正你外围都是填满的，直接递归到 $n\le 4$ 的时候判掉即可。

随便玩一下填出来剩两个：

```
0110-->0110-->0110-->0110-->0111-->0111
1001-->1001-->1001-->1101-->1101-->1101
1001-->1011-->1111-->1111-->1111-->1111
1110-->1110-->1110-->1110-->1110-->1111
```

然后我们来证明一下为什么答案上界是 $n^2-2$：考虑记 $sum$ 为“当前能够相互攻击的皇后有多少对”，容易想到加入一个点这个 $sum$ 必定增加一个偶数，所以任意时刻合法的 $sum$ 一定为偶数。考虑一个满的棋盘，因为每个点贡献均为奇数，所以 $sum$ 为偶数，而最后一步增加的贡献一定是奇数，这就说明在 $n^2-1$ 的时候 $sum$ 为奇数，与前面推出的 $sum$ 为偶数冲突，说明 $n^2-1$ 并不是可达状态。

注意大矩阵递归到小矩阵是左右翻转的。

代码挺好写，还没调就一遍过了。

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
struct zyx{
    int x,y;
};
vector<zyx> ans3,ans4;

void solve(int x,int n,int flag){
    if(n<=4){
        if(n==4){
            if(flag==0){
                for(int i=1;i<(int)ans4.size();i++)
                    cout<<x+ans4[i].x<<" "<<x+ans4[i].y<<'\n';
            }
            else{
                for(int i=1;i<(int)ans4.size();i++)
                    cout<<x+ans4[i].x<<" "<<x+n-ans4[i].y+1<<'\n';
            }
        }
        else if(n==3){
            if(flag==0){
                for(int i=1;i<(int)ans3.size();i++)
                    cout<<x+ans3[i].x<<" "<<x+ans3[i].y<<'\n';
            }
            else{
                for(int i=1;i<(int)ans3.size();i++)
                    cout<<x+ans3[i].x<<" "<<x+n-ans3[i].y+1<<'\n';
            }
        }
        return;
    }
    else{
        vector<zyx> temp;
        temp.clear();
        temp.push_back((zyx){n-1,n});
        int hang=n-1,lie=n-2,f=0;
        while(hang>1||lie>1){
            if(f==0){
                if(hang>2){
                    temp.push_back((zyx){n,hang});
                    temp.push_back((zyx){n,hang-1});
                    hang-=2;
                }
                else if(hang==2){
                    temp.push_back((zyx){n,hang});
                    hang--;
                }
            }
            else{
                if(lie>2){
                    temp.push_back((zyx){lie,n});
                    temp.push_back((zyx){lie-1,n});
                    lie-=2;
                }
                else if(lie==2){
                    temp.push_back((zyx){lie,n});
                    lie--;
                }
            }
            f=1-f;
        }
        temp.push_back((zyx){1,2});
        hang=3,lie=2,f=0;
        while(hang<n||lie<n){
            if(f==0){
                if(lie<n-1){
                    temp.push_back((zyx){lie,1});
                    temp.push_back((zyx){lie+1,1});
                    lie+=2;
                }
                else if(lie==n-1){
                    temp.push_back((zyx){lie,1});
                    lie++;
                }
            }
            else{
                if(hang<n-1){
                    temp.push_back((zyx){1,hang});
                    temp.push_back((zyx){1,hang+1});
                    hang+=2;
                }
                else if(hang==n-1){
                    temp.push_back((zyx){1,hang});
                    hang++;
                }
            }
            f=1-f;
        }
        temp.push_back((zyx){n-1,n-1});
        temp.push_back((zyx){n,n});
        temp.push_back((zyx){1,n});
        temp.push_back((zyx){1,1});
        if(flag==0){
            for(int i=0;i<(int)temp.size();i++)
                cout<<x+temp[i].x<<" "<<x+temp[i].y<<'\n';
        }
        else{
            for(int i=0;i<(int)temp.size();i++)
                cout<<x+temp[i].x<<" "<<x+n-temp[i].y+1<<'\n';
        }
        solve(x+1,n-2,1-flag);
    }
}
void init(){
    ans4.push_back((zyx){4,1});
    ans4.push_back((zyx){3,4});
    ans4.push_back((zyx){4,3});
    ans4.push_back((zyx){4,2});
    ans4.push_back((zyx){2,4});
    ans4.push_back((zyx){1,2});
    ans4.push_back((zyx){2,1});
    ans4.push_back((zyx){3,1});
    ans4.push_back((zyx){1,3});
    ans4.push_back((zyx){3,3});
    ans4.push_back((zyx){3,2});
    ans4.push_back((zyx){2,2});
    ans4.push_back((zyx){1,4});
    ans4.push_back((zyx){4,4});

    ans3.push_back((zyx){3,1});
    ans3.push_back((zyx){2,3});
    ans3.push_back((zyx){2,1});
    ans3.push_back((zyx){3,3});
    ans3.push_back((zyx){2,2});
    ans3.push_back((zyx){1,1});
    ans3.push_back((zyx){1,2});
    ans3.push_back((zyx){1,3});
    ans3.push_back((zyx){3,2});
}
int main(){
    int n=read();
    init();
    if(n<=4){
        if(n==4){
            cout<<14<<'\n';
            for(int i=0;i<(int)ans4.size();i++)
                cout<<ans4[i].x<<" "<<ans4[i].y<<'\n';
        }
        else if(n==3){
            cout<<9<<'\n';
            for(int i=0;i<(int)ans3.size();i++)
                cout<<ans3[i].x<<" "<<ans3[i].y<<'\n';
        }
        else if(n==2){
            cout<<1<<'\n';
            cout<<1<<" "<<1;
        }
        else if(n==1){
            cout<<1<<'\n';
            cout<<1<<" "<<1;
        }
        return 0;
    }
    if(n%2)cout<<n*n<<'\n';
    else cout<<n*n-2<<'\n';
    cout<<n<<" "<<1<<'\n';
    solve(0,n,0);
    return 0;
}
```

闲话：哦现在主题库口糊题解居然不能交了，痛苦面具。
