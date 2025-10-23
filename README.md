# 34-11 Pass eventhandler to child component and handle event

## We will declear event handler function there where are state is decleared. 
## we can pass parent to child event handler
### ==> function Shop(){ // Parent
###         const [products, setProducts] = useState([]);
###         function handleAddProduct(product){
###             console.log(product);
###         }
###         return (<Product handleAddProduct={handleAddProduct} product={products[0]}></Product>)
###     }

### ==> function Product(props){ // Child
###         return(<button onClick={() => props.handleAddProduct(props.product)}>)
###     }