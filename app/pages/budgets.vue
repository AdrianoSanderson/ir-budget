<template>
    <UHeader :toggle=false class="bg-primary-50">
        <template #title>
        <img class="h-10 w-auto" src="/logo.png" />
        </template>
    </UHeader>
    <div class="max-w-4xl mx-auto p-6 space-y-8">

        <h1 class="text-3xl font-bold text-yellow-600">Formulário de Orçamento - Imposto de Renda</h1>
        <p>Responda algumas perguntas rápidas e descubra o valor do seu imposto de renda em poucos segundos.</p>
        <p class="text-sm text-gray-500 -mt-4"><span class="text-red-500">*</span> Campos obrigatórios</p>

        <!-- Dados -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-black">
            <UFormField label="Nome" required>
                <UInput 
                    v-model="form.name"
                    class="w-full"
                    id="name"
                    :ui="{
                        base: 'text-black'
                    }"
                />
            </UFormField>

            <UFormField label="Email" required>
                <UInput 
                    v-model="form.email"
                    class="w-full"
                    id="email"
                    :ui="{
                        base: 'text-black'
                    }"
                />
            </UFormField>

            <UFormField label="Telefone" required>
                <UInput 
                    v-model="form.phone"
                    class="w-full"
                    v-maska="'(##) #####-####'"
                    placeholder="(91) 99999-9999"
                    id="phone" 
                    :ui="{
                        base: 'text-black'
                    }"
                />
            </UFormField>
        </div>


        <!-- COMPONENTE RADIO INLINE -->
        <template v-for="(question, i) in [
            { id:'hasDependents', text:'1. Serão informados dependentes na declaração?' },
            { id:'hasFixedIncome', text:'2. Possui investimentos em Renda Fixa?' },
            { id:'hasVariableIncome', text:'3. Possui investimentos em renda variável (Bolsa de Valores)?' },
            { id:'hasMainIncome', text:'4. Teve rendimentos de salário, pró-labore, aposentadoria ou pensão?' },
            { id:'hasRentIncome', text:'5. Teve rendimentos de aluguéis de bens móveis ou imóveis?' },
            { id:'hasOtherIncome', text:'7. Teve outros rendimentos como: pensão alimentícia, doações ou heranças recebidas no ano de 2025?' },
            { id:'isSelfEmployed', text:'8. Trabalhou como autônomo (Pessoa Física) no ano de 2025?' },
            { id:'hasAssets', text:'9. Possui bens e direitos a declarar, como valores em conta bancária, imóveis, veículos, etc.?' },
            { id:'hasDebts', text:'10. Possui dívidas?' },
            { id:'hasDeductibleExpenses', text:'11. Possui comprovantes de despesas médicas, com educação, ou de outras despesas dedutíveis?' },
            { id:'hasCapitalGains', text:'12. Efetuou venda de bens móveis ou imóveis com ganho de capital em 2025?' }
        ]" :key="question.id">

        <div :id="question.id" class="border rounded-lg p-4 space-y-3">
            <p class="font-semibold">{{ question.text }}<span class="text-red-500">*</span></p>

            <div class="flex gap-4 flex-wrap">

            <!-- SIM -->
            <button
                type="button"
                class="flex items-center gap-2 px-4 py-2 border rounded-lg focus:outline-none focus:ring"
                role="radio"
                :aria-checked="form[question.id] === true"
                @click="setValue(question.id, true)"
            >
                <span class="w-4 h-4 rounded-full border flex items-center justify-center">
                <span v-if="form[question.id] === true" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Sim
            </button>

            <!-- NÃO -->
            <button
                type="button"
                class="flex items-center gap-2 px-4 py-2 border rounded-lg focus:outline-none focus:ring"
                role="radio"
                :aria-checked="form[question.id] === false"
                @click="setValue(question.id, false)"
            >
                <span class="w-4 h-4 rounded-full border flex items-center justify-center">
                <span v-if="form[question.id] === false" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Não
            </button>

            </div>

            <!-- Condicionais -->
            <UInput 
                v-if="question.id==='hasDependents' && form.hasDependents"
                v-model="form.dependents"
                type="number"
                placeholder="Número de dependentes"
                :ui="{
                    base: 'text-black'
                }"
            />

            <UTextarea
                v-if="question.id==='hasVariableIncome' && form.hasVariableIncome"
                v-model="form.investmentDetails"
                placeholder="Informe os investimentos"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <UTextarea
                v-if="question.id==='hasMainIncome' && form.hasMainIncome"
                v-model="form.mainIncomeDescription"
                placeholder="Informe a fonte de renda"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <UTextarea
                v-if="question.id==='hasRentIncome' && form.hasRentIncome"
                v-model="form.rentDetails"
                placeholder="Informe o rendimento"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <div v-if="question.id==='hasRentIncome' && form.hasRentIncome">
            <p>Carnê-leão foi preenchido?</p>
            <div class="flex gap-4 mt-2">

                <button type="button" class="flex items-center gap-2 px-4 py-2 border rounded-lg"
                @click="form.didCarnetLeao = true">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.didCarnetLeao === true" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Sim
                </button>

                <button type="button" class="flex items-center gap-2 px-4 py-2 border rounded-lg"
                @click="form.didCarnetLeao = false">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.didCarnetLeao === false" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Não
                </button>

            </div>
            </div>

            <UTextarea
                v-if="question.id==='hasOtherIncome' && form.hasOtherIncome"
                v-model="form.otherIncomeDescription"
                placeholder="Informe o rendimento"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <div v-if="question.id==='isSelfEmployed' && form.isSelfEmployed">
            <p>Ultrapassou o limite?</p>
            <div class="flex gap-4 mt-2">
                <button @click="form.exceededAutonomousLimit = true" class="flex items-center gap-2 px-4 py-2 border rounded-lg">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.exceededAutonomousLimit === true" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Sim
                </button>

                <button @click="form.exceededAutonomousLimit = false" class="flex items-center gap-2 px-4 py-2 border rounded-lg">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.exceededAutonomousLimit === false" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Não
                </button>
            </div>
            </div>

            <UTextarea
                v-if="question.id==='hasAssets' && form.hasAssets"
                v-model="form.assetsDescription"
                placeholder="Informe os bens e direitos"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <UTextarea
                v-if="question.id==='hasDeductibleExpenses' && form.hasDeductibleExpenses"
                v-model="form.deductibleExpensesDescription"
                placeholder="Informe as despesas dedutíveis"
                class="w-1/2 max-sm:w-full"
                :ui="{
                    base: 'text-black'
                }"
            />

            <div v-if="question.id==='hasCapitalGains' && form.hasCapitalGains">
            <p>Fez o preenchimento da GCAP e recolheu o IR devido?</p>
            <div class="flex gap-4 mt-2">
                <button @click="form.didFillGcap = true" class="flex items-center gap-2 px-4 py-2 border rounded-lg">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.didFillGcap === true" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Sim
                </button>

                <button @click="form.didFillGcap = false" class="flex items-center gap-2 px-4 py-2 border rounded-lg">
                <span class="w-4 h-4 border rounded-full flex items-center justify-center">
                    <span v-if="form.didFillGcap === false" class="w-2 h-2 bg-black rounded-full"/>
                </span>
                Não
                </button>
            </div>
            </div>

        </div>

        </template>

        <!-- Observações -->
        <UTextarea
            v-model="form.notes"
            placeholder="Outras informações"
            class="w-1/2 max-sm:w-full"
            :ui="{
                base: 'text-black'
            }"
        />

        <div class="flex justify-center">
            <UButton block size="lg" class="w-1/2 bg-yellow-500 text-black hover:bg-primary-400 max-sm:w-full" :loading="loading" @click="submit">
                Ver meu orçamento agora
            </UButton>
        </div>


    </div>
</template>

<script setup lang="ts">
    import { vMaska } from "maska/vue"

    const toast = useToast()
    const form = reactive({
        name: '',
        email: '',
        phone: '',

        hasDependents: null as boolean | null,
        dependents: null as number | null,

        hasFixedIncome: null as boolean | null,
        hasVariableIncome: null as boolean | null,
        investmentDetails: '',

        hasMainIncome: null as boolean | null,
        mainIncomeDescription: '',

        hasRentIncome: null as boolean | null,
        rentDetails: '',
        didCarnetLeao: null as boolean | null,

        hasOtherIncome: null as boolean | null,
        otherIncomeDescription: '',

        isSelfEmployed: null as boolean | null,
        exceededAutonomousLimit: null as boolean | null,

        hasAssets: null as boolean | null,
        assetsDescription: '',

        hasDebts: null as boolean | null,

        hasDeductibleExpenses: null as boolean | null,
        deductibleExpensesDescription: '',

        hasCapitalGains: null as boolean | null,
        didFillGcap: null as boolean | null,

        notes: ''
    })

    const loading = ref(false)

    const validate = () => {
        const required = [
            'name','email','phone',
            'hasDependents','hasFixedIncome','hasVariableIncome',
            'hasMainIncome','hasRentIncome','hasOtherIncome',
            'isSelfEmployed','hasAssets','hasDebts',
            'hasDeductibleExpenses','hasCapitalGains'
        ]

        for (const key of required) {
            if (form[key] === null || form[key] === '') {
            toast.add({
                title: 'Campos obrigatórios',
                description: 'Preencha todas as perguntas antes de continuar.',
                color: 'error',
                ui: {
                    title: 'text-red-500',
                    description: 'text-gray-800'
                }
            })

            document.getElementById(key)?.scrollIntoView({
                behavior: 'smooth',
                block: 'center'
            })
            return false
            }
        }
        return true
    }

    // limpa payload
    const buildPayload = () => {
        const payload: any = {}

        Object.entries(form).forEach(([k, v]) => {
            if (v !== null && v !== '') {
            if (k === 'phone') {
                payload[k] = String(v).replace(/\D/g, '') // 👈 limpa aqui
            } else {
                payload[k] = v
            }
            }
        })

        return payload
    }

    const submit = async () => {
        if (!validate()) return

        loading.value = true

        try {
            const payload = buildPayload()

            const { data, error } = await useFetch(
            'https://ir-budget-api.onrender.com/budgets',
            {
                method: 'POST',
                body: payload
            }
            )

            if (error.value) throw error.value

            navigateTo(`/resultBudgets?value=${data.value.price}`)
            

        } catch {
            alert('Erro ao enviar')
        } finally {
            loading.value = false
        }
    }

    // helper radio
    const setValue = (field: any, value: boolean) => {
        form[field] = value
    }

    useHead({
        title: 'Orçamento IRPF',
        link: [
            { rel: 'icon', type: 'image/png', href: '/favicon.png' }
        ]
    })
</script>