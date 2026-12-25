### 翻译表

我们可以先把「约束」翻译成人类能看懂的语言。

|    原文    |          译文          |
|:-----------:|:---------------------:|
|$x_i\to x_j$ |$(x_i, x_j)\neq (1, 0)$|
|$x_j\to x_i$ |$(x_i, x_j)\neq (0, 1)$|
|$!x_i\to x_j$|$(x_i, x_j)\neq (0, 0)$|
|$!x_j\to x_i$|           ^           |
|$x_i\to !x_j$|$(x_i, x_j)\neq (1, 1)$|
|$x_j\to !x_i$|           ^           |

我们可以用「约束」的组合来表达一些高级的语法。

|    语法    | 「约束」组合 |
|:-----------:|:-----------:|
| $x_i = x_j$ |$x_i\to x_j$ |
|      ^      |$x_j\to x_i$ |
|$x_i\neq x_j$|$!x_i\to x_j$|
|      ^      |$x_i\to !x_j$|
|  $x_i = 1$  |$x_j\to x_i$ |
|      ^      |$!x_i\to x_j$|
|  $x_i = 0$  |$x_i\to x_j$ |
|      ^      |$x_i\to !x_j$|

但这些都不是重点，因为这和以下做法没有半毛钱关系！

### 做法

我们可以枚举每对 $(x_i ,x_j)$，求出所有「约束」，然后直接深搜看是否只能搜出 $3$ 个数组，如果搜出更多就可以直接输出 `-1` 结束了。

如果「约束」超过 $500$ 个的限制怎么办？很简单，随机扔掉一些，看剩下的约束是否只能搜出 $3$ 个数组，如果搜出更多就重新扔，直到正好搜出 $3$ 个输出答案或者要超时了输出 `-1`。

### 代码

```cpp
#include<bitset>
#include<iostream>
#include<vector>
int n;
std::bitset<51>vals[3],val;
struct constraint{
    int a,b;
    bool f1,f2;
    constraint(int a,int b,bool f1,bool f2):a(a),b(b),f1(f1),f2(f2){}
    void out()const&{
        std::cerr<<"(x"<<a<<", x"<<b<<") != ("<<f1<<", "<<f2<<")\n";
        if(f1){
            if(f2){
                if(rand()&1){
                    printf("x%d -> !x%d\n",a,b);
                }
                else{
                    printf("x%d -> !x%d\n",b,a);
                }
            }
            else{
                printf("x%d -> x%d\n",a,b);
            }
        }
        else{
            if(f2){
                printf("x%d -> x%d\n",b,a);
            }
            else{
                if(rand()&1){
                    printf("!x%d -> x%d\n",a,b);
                }
                else{
                    printf("!x%d -> x%d\n",b,a);
                }
            }
        }
    }
};
constraint rand_pick(std::vector<constraint>&v){
    int index=rand()%v.size();
    constraint res=v[index];
    v[index]=v.back();
    v.pop_back();
    return res;
}
std::vector<constraint>constraints,no_use_constraints;
int t;
void dfs(int index=1){
    for(const constraint&c:constraints){
        if(c.b<index&&val[c.a]==c.f1&&val[c.b]==c.f2){
            return;
        }
    }
    if(index==n+1){
        t++;
        return;
    }
    dfs(index+1);
    if(t==4)return;
    val.set(index);
    dfs(index+1);
    val.reset(index);
}
int main(){
    scanf("%d",&n);
    for(int i=0;i<3;i++){
        for(int j=1;j<=n;j++){
            int temp;
            scanf("%d",&temp);
            if(temp){
                vals[i].set(j);
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            std::bitset<4>b;
            for(int k=0;k<3;k++){
                b.set((vals[k][i]<<1)|vals[k][j]);
            }
            for(int k=0;k<4;k++){
                if(!b.test(k)){
                    constraints.push_back({i,j,k>>1,k&1});
                }
            }
        }
    }
    dfs();
    if(t==4){
        puts("-1");
        return 0;
    }
    while(constraints.size()>500){
        no_use_constraints.push_back(rand_pick(constraints));
    }
    for(clock_t start=clock();clock()-start<0.9*CLOCKS_PER_SEC;){
        t=0;
        dfs();
        if(t==3){
            printf("%zu\n",constraints.size());
            for(const constraint&c:constraints){
                c.out();
            }
            return 0;
        }
        no_use_constraints.push_back(rand_pick(constraints));
        constraints.push_back(rand_pick(no_use_constraints));
    }
    puts("-1");
    return 0;
}
```
