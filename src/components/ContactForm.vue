<template>
    <Form @submit="submitContact" :validation-schema="contactFormSchema">
        <div class="form-group">
            <label for="name">Tên</label>
            <Field
                name="name"
                type="text"
                class="form-control"
                v-model="contactLocal.name"
            />
            <ErrorMessage name="name" class="error-feedback" />
        </div>
        <div class="form-group">
            <label for="email">E-mail</label>
            <Field
                name="email"
                type="email"
                class="form-control"
                v-model="contactLocal.email"
            />
            <ErrorMessage name="email" class="error-feedback" />
        </div>
        <div class="form-group">
            <label for="address">Địa chỉ</label>
            <Field
                name="address"
                type="text"
                class="form-control"
                v-model="contactLocal.address"
            />
            <ErrorMessage name="address" class="error-feedback" />
        </div>
        <div class="form-group">
            <label for="phone">Điện thoại</label>
            <Field
                name="phone"
                type="tel"
                class="form-control"
                v-model="contactLocal.phone"
            />
            <ErrorMessage name="phone" class="error-feedback" />
        </div>
      <div class="form-group">
            <label class="d-block"><strong>Sở thích:</strong></label>
            <div class="border rounded p-2 bg-light">
                <!-- CẤP 1: Xếp ngang (tự xuống 2 dòng trên khung nhỏ) -->
                <div class="row">
                    <div
                        class="col-6 mb-1"
                        v-for="(group, gIndex) in hobbyGroups"
                        :key="gIndex"
                    >
                        <div class="form-check">
                            <input
                                :id="'group-' + gIndex"
                                type="checkbox"
                                class="form-check-input"
                                :value="group.category"
                                v-model="selectedCategories"
                                @change="onCategoryChange(group)"
                            />
                            <label
                                :for="'group-' + gIndex"
                                class="form-check-label font-weight-bold text-primary"
                            >
                                {{ group.category }}
                            </label>
                        </div>
                    </div>
                </div>

                <!-- CẤP 2: Chỉ hiện các nhóm Cấp 1 đã được tick chọn -->
                <div
                    v-if="selectedCategories.length > 0"
                    class="mt-2 pt-2 border-top"
                >
                    <div
                        v-for="(group, gIndex) in activeGroups"
                        :key="gIndex"
                        class="mb-2"
                    >
                        <small class="text-muted font-weight-bold d-block mb-1">
                            {{ group.category }}:
                        </small>
                        <div class="row pl-3">
                            <div
                                class="col-4"
                                v-for="(item, iIndex) in group.items"
                                :key="iIndex"
                            >
                                <div class="form-check">
                                    <input
                                        :id="'hobby-' + gIndex + '-' + iIndex"
                                        type="checkbox"
                                        class="form-check-input"
                                        :value="item"
                                        v-model="contactLocal.hobbies"
                                    />
                                    <label
                                        :for="'hobby-' + gIndex + '-' + iIndex"
                                        class="form-check-label"
                                    >
                                        {{ item }}
                                    </label>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="form-group form-check">
            <input
                name="favorite"
                type="checkbox"
                class="form-check-input"
                v-model="contactLocal.favorite"
            />
            <label for="favorite" class="form-check-label">
                <strong>Liên hệ yêu thích</strong>
            </label>
        </div>
        <div class="form-group">
            <button class="btn btn-primary">
                <i class="fas fa-save"></i> Lưu
            </button>
            <button
                v-if="contactLocal._id"
                type="button"
                class="ml-2 btn btn-danger"
                @click="deleteContact"
            >
                <i class="fas fa-trash"></i> Xóa
            </button>
            <button
                type="button"
                class="ml-2 btn btn-secondary"
                @click="Cancel"
            >
                Thoát
            </button>
        </div>
    </Form>
</template>

<script>
import * as yup from "yup";
import { Form, Field, ErrorMessage } from "vee-validate";

export default {
    components: {
        Form,
        Field,
        ErrorMessage,
    },
    emits: ["submit:contact", "delete:contact"],
    props: {
        contact: { type: Object, required: true },
    },
   data() {
        const contactFormSchema = yup.object().shape({
            name: yup
                .string()
                .required("Tên phải có giá trị.")
                .min(2, "Tên phải ít nhất 2 ký tự.")
                .max(50, "Tên có nhiều nhất 50 ký tự."),
            email: yup
                .string()
                .email("E-mail không đúng.")
                .max(50, "E-mail tối đa 50 ký tự."),
            address: yup.string().max(100, "Địa chỉ tối đa 100 ký tự."),
            phone: yup
                .string()
                .matches(
                    /((09|03|07|08|05)+([0-9]{8})\b)/g,
                    "Số điện thoại không hợp lệ."
                ),
        });

        const initialHobbies = Array.isArray(this.contact.hobbies)
            ? [...this.contact.hobbies]
            : [];

        const hobbyGroups = [
            {
                category: "Thể thao",
                items: ["Bóng đá", "Cầu lông", "Chạy bộ"],
            },
            {
                category: "Âm nhạc & Giải trí",
                items: ["Nghe nhạc", "Xem phim", "Chơi game"],
            },
            {
                category: "Du lịch & Khám phá",
                items: ["Du lịch", "Cắm trại", "Chụp ảnh"],
            },
            {
                category: "Đời sống & Cá nhân",
                items: ["Nấu ăn", "Đọc sách", "Cà phê"],
            },
        ];

        // Tự động tick sẵn nhóm Cấp 1 nếu liên hệ đã có sẵn sở thích thuộc nhóm đó (khi Hiệu chỉnh)
        const selectedCategories = hobbyGroups
            .filter((group) =>
                group.items.some((item) => initialHobbies.includes(item))
            )
            .map((group) => group.category);

        return {
            contactLocal: {
                ...this.contact,
                hobbies: initialHobbies,
            },
            hobbyGroups,
            selectedCategories,
            contactFormSchema,
        };
    },
    computed: {
        activeGroups() {
            return this.hobbyGroups.filter((group) =>
                this.selectedCategories.includes(group.category)
            );
        },
    },
    methods: {
        onCategoryChange(group) {
            // Nếu bỏ chọn nhóm Cấp 1 thì xóa luôn các sở thích con thuộc nhóm đó
            if (!this.selectedCategories.includes(group.category)) {
                this.contactLocal.hobbies = this.contactLocal.hobbies.filter(
                    (hobby) => !group.items.includes(hobby)
                );
            }
        },
        submitContact() {
            this.$emit("submit:contact", this.contactLocal);
        },
        deleteContact() {
            this.$emit("delete:contact", this.contactLocal._id);
        },
        Cancel() {
            const reply = window.confirm(
                "You have unsaved changes! Do you want to leave?"
            );
            if (!reply) {
                return false;
            } else this.$router.push({ name: "contactbook" });
        },
    },
};
</script>

<style scoped>
@import "@/assets/form.css";
</style>