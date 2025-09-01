<template>
<div class="container">
            <h1>Comentários</h1>
            <FormTodo v-on:add-todo="addComment"></FormTodo>
                <div class="list-group">
                    <p v-if="comments.length <= 0">Sem comentários...</p>
                    <div class="list-group-item" v-for="(comment, index) in allComments">
                        <span class="comment__author">Author: <strong> {{comment.name}} </strong></span>
                        <p>{{comment.message}}</p>
                        <div>
                            <a href="#" title="Excluir" v-on:click.prevent="removeComment(index)">Excluir</a>
                        </div>
                    </div>
                </div>
            </div>
</template>
<script>
import FormTodo from './FormTodo.vue'
export default{
    components:{
        FormTodo
    },
    data(){
            return{
                comments: []
                }
            },
            methods:{
                addComment(comment){
                    this.comments.push(comment)
                },
                removeComment(index){
                    this.comments.splice(index, 1) //metodo pra apagar, splice ele remove o que tá no index
                },
            },
            computed: { //útil para não botar lógica dentro do template
                    allComments (){
                        return this.comments.map(comment => ({
                            ...comment,
                            name: comment.name.trim() === '' ? 'Anônimo' : comment.name
                        }))
                    }
                },
            watch: { //observer, dá pra usar essa lógica pra atualizar sempre q precisar num banco de dados por exemplo
                comments(val){
                    console.log('val', val)
                }
            }
}

</script>
