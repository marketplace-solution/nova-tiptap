<template>
    <div>
        <div
            v-if="modelValue"
            style="
                display: flex;
                align-items: center;
                gap: 10px;
                border: 1px solid #cbd5e1;
                border-radius: 8px;
                padding: 8px 12px;
                background: #f8fafc;
            "
        >
            <span style="flex: 1; min-width: 0; font-size: 0.9rem; color: #1e293b;">
                <strong v-text="'#' + modelValue"></strong>
                <span v-if="label" v-text="' ' + label"></span>
            </span>

            <button
                type="button"
                style="font-size: 0.8rem; color: #64748b; background: none; border: none; cursor: pointer;"
                @click="clear"
            >
                Changer
            </button>
        </div>

        <div v-else>
            <input
                type="text"
                placeholder="Rechercher un produit du catalogue du site (nom ou marque)"
                style="
                    width: 100%;
                    border: 1px solid #cbd5e1;
                    border-radius: 8px;
                    padding: 9px 12px;
                    font-size: 0.9rem;
                    color: #1e293b;
                    background: #ffffff;
                "
                v-model="query"
                @input="search"
                @keydown.enter.prevent="search"
            />

            <div
                v-if="message"
                style="font-size: 0.8rem; color: #64748b; margin-top: 6px;"
                v-text="message"
            ></div>

            <div
                v-if="results.length"
                style="margin-top: 8px; max-height: 240px; overflow-y: auto; border: 1px solid #e2e8f0; border-radius: 8px;"
            >
                <button
                    v-for="product in results"
                    :key="product.id"
                    type="button"
                    style="
                        display: flex;
                        align-items: center;
                        gap: 10px;
                        width: 100%;
                        padding: 8px 12px;
                        background: #ffffff;
                        border: none;
                        border-bottom: 1px solid #f1f5f9;
                        cursor: pointer;
                        text-align: left;
                    "
                    @click="select(product)"
                >
                    <img
                        v-if="product.image"
                        :src="product.image"
                        style="width: 36px; height: 36px; object-fit: contain; flex-shrink: 0;"
                    />
                    <span style="flex: 1; min-width: 0; font-size: 0.85rem; color: #1e293b;">
                        <span
                            v-if="product.brand"
                            style="display: block; font-size: 0.7rem; color: #94a3b8; text-transform: uppercase;"
                            v-text="product.brand"
                        ></span>
                        <span v-text="product.name"></span>
                    </span>
                </button>
            </div>
        </div>
    </div>
</template>

<script>
/**
 * Sélecteur d'un produit du catalogue du site de l'article, pour le bloc produit et le
 * lien produit. La recherche passe par l'URL fournie par le champ PHP (`productSearchUrl`),
 * limitée au catalogue du site de l'article `productSearchPostId`.
 */
export default {
    props: {
        modelValue: { type: [String, Number], default: '' },
        label: { type: String, default: '' },
        searchUrl: { type: String, default: null },
        postId: { type: [String, Number], default: null },
    },

    emits: ['update:modelValue', 'update:label'],

    data() {
        return {
            query: '',
            results: [],
            message: '',
            timer: null,
        };
    },

    methods: {
        search() {
            clearTimeout(this.timer);

            if (!this.searchUrl || !this.postId) {
                this.message = 'Enregistrer l\'article une première fois pour choisir un produit.';

                return;
            }

            if (this.query.trim().length < 2) {
                this.results = [];
                this.message = '';

                return;
            }

            this.timer = setTimeout(() => {
                Nova.request()
                    .get(this.searchUrl, {
                        params: { blog_post_id: this.postId, query: this.query.trim(), sort: 'rating', per_page: 20 },
                    })
                    .then((response) => {
                        this.results = response.data.products || [];
                        this.message = this.results.length ? '' : 'Aucun produit du catalogue du site pour cette recherche.';
                    })
                    .catch(() => {
                        this.results = [];
                        this.message = 'La recherche a échoué.';
                    });
            }, 300);
        },

        select(product) {
            this.$emit('update:modelValue', String(product.id));
            this.$emit('update:label', product.name || '');
            this.results = [];
            this.query = '';
        },

        clear() {
            this.$emit('update:modelValue', '');
            this.$emit('update:label', '');
        },
    },
};
</script>
